---
tags: [kernel, procfs, namespace, pid]
created: 2026-12-12
source: conversation
---

# PID / task_struct / procfs：一次投影的三层结构

**进程是全局唯一对象，PID 是相对坐标；要看见它，就必须先选定一个视角；这个视角一旦在 mount 时固定，就不能再改。**

全文一条链：**对象 → 名字 → 投影 → 投影参数 → 错配故障**。每一节都是上一节的推论。

源码基准：`/data/linux-6.6.117`（与宿主内核 6.6.117 一致）。文中 `file:line` 均可在该目录核对。

---

## 0. 三层链条

```
                 mount 时刻 → 选一个 pid namespace（字典）
                        │
mount namespace ────────┴──→ /proc/<name> → struct pid → task_struct → 文本
（决定看哪一份 /proc）              ↑            ↑
                              name 是相对坐标   对象唯一
```

三个对象各回答一个问题：

| 对象 | 回答 | 本质 |
|---|---|---|
| `task_struct` | 这是个什么 | 内核里的进程实体 |
| `struct pid` | 怎么找到它、它叫什么 | 名字/坐标，可被外部持有 |
| `procfs` | 怎么看见它 | 按名投影出的视图层 |

---

## 1. 第一层：对象 —— task_struct

### 1.1 Linux 没有"进程 vs 线程"两个内核对象

`clone(2)` 的 flags 决定新 task 共享哪些指针：

```c
CLONE_VM      → 共享 mm_struct       （同一地址空间）
CLONE_FILES   → 共享 files_struct    （同一 fd 表）
CLONE_FS      → 共享 fs_struct       （同一 cwd/root）
CLONE_SIGHAND → 共享 sighand_struct  （同一信号处理表）
CLONE_THREAD  → 共享 signal_struct   （同一线程组、同一 tgid）
```

`fork()` 一个都不传，`pthread_create()` 传一整套。于是"进程/线程"的差别从**两个对象类型**降级成**同一结构体上几根指针指向谁**。

共享 `signal_struct` 带来的后果（线程组退出、信号投递语义）见 [[linux线程信号与进程级退出]]。

**动机：少一套抽象，多一套共享规则。** 调度器、信号、统计只有一条代码路径。

### 1.2 核心状态（按功能分组）

**身份与名字**
```c
pid_t              pid;          /* init_pid_ns 下的号，不是"当前 ns 的号" */
pid_t              tgid;         /* 线程组 id，用户眼里的"进程号" */
struct pid        *thread_pid;   /* 真正的名字对象 */
char               comm[TASK_COMM_LEN];  /* 15 字节，ps 的 COMMAND 列 */
```

**调度（热数据，内嵌）**：`__state`、`prio`、`policy`、`sched_entity se`、`on_rq`

**内存**：`mm`（内核线程为 NULL）、`active_mm`（借用的地址空间）

**资源与权限（冷数据，指针外置，可共享）**
```c
struct fs_struct     *fs;
struct files_struct  *files;
struct signal_struct *signal;   /* 线程组共享：rlimit、统计、线程链表 */
struct sighand_struct *sighand;
const struct cred    *cred, *real_cred;
struct nsproxy       *nsproxy;  /* mnt/pid/net/ipc/uts/cgroup ns */
```

**关系**：`tasks`（全局链表节点）、`parent/real_parent`、`children/sibling`、`ptrace_entry`

**上下文与统计**：`thread_struct thread`（寄存器/FPU/TLS）、`utime/stime/start_time`、`nvcsw/nivcsw`

### 1.3 为什么这么大还能跑：冷热分离

- **热字段内嵌**：`__state`、`se`、`prio` 和调度器同一条缓存行；
- **冷字段外置**：`mm`、`files`、`signal`、`cred` 全是指针，且可被多个 task 共享。

一刀解决两件事：遍历 runqueue 不把 `files_struct` 拖进 cache；线程共享不需要任何特殊逻辑（只是指针相同），`fork()` 的 COW 只是引用计数 + 页表只读。

**代价明确**：结构体膨胀，字段布局对性能敏感（`pahole` 反复分析的正是它）。

---

## 2. 第二层：名字 —— struct pid

### 2.1 task->pid 只是缓存

```c
/* kernel/fork.c:2570 */
p->pid = pid_nr(pid);
```

```c
/* include/linux/pid.h:182 */
static inline pid_t pid_nr(struct pid *pid)
{
	pid_t nr = 0;
	if (pid)
		nr = pid->numbers[0].nr;   /* 永远取 level 0 */
	return nr;
}
```

**`task->pid` 存的永远是 init_pid_ns 下的号。** 所以任何"按号找进程"都不能拿它直接比较，必须翻译：

```c
pid_nr_ns(task->thread_pid, target_ns);
```

这是后文 `/proc/self` 失败的总根源。

### 2.2 struct pid 的真实形态

```c
/* include/linux/pid.h:61 */
struct pid
{
	refcount_t count;
	unsigned int level;
	spinlock_t lock;
	struct hlist_head tasks[PIDTYPE_MAX];  /* PID/TGID/PGID/SID */
	struct hlist_head inodes;              /* 引用我的 procfs inode */
	wait_queue_head_t wait_pidfd;
	struct rcu_head rcu;
	struct upid numbers[];                 /* 柔性数组 */
};
```

两个容易记错的点：

**① `numbers[]` 是柔性数组，不是 `[MAX_PID_NS_LEVEL+1]`。**
`MAX_PID_NS_LEVEL = 32`（`include/linux/pid_namespace.h:15`）只用于限制嵌套深度；实际大小按层分配：

```c
/* kernel/pid_namespace.c:51 */
len = struct_size_t(struct pid, numbers, level + 1);
```

用多少分配多少，不让每个进程背 32 层空数组。

**② `tasks[PIDTYPE_MAX]` 让一个号有四种法律身份。**
PID/TGID/PGID/SID 各挂一个 hlist。组内成员不重复挂在 TGID 下，靠 `signal->thread_head` 遍历。

### 2.3 名字与对象分离的动机

`struct pid` 的注释把理由写得很直白（`include/linux/pid.h:40`）：

> *Holding a reference to struct pid solves both of these problems. It is small so holding a reference does not consume a lot of resources, and since a new struct pid is allocated when the numeric pid value is reused (when pids wrap around) we don't mistakenly refer to new processes.*

即：**task 会死，pid 不会立刻死。** 进程退出后 task 被 RCU 释放，但只要还有人在用这个号，`struct pid` 就活着：

- `wait4()` 要等它
- `pidfd_open()` 的 fd 指向它
- `/proc/[pid]` 的 inode 缓存指向它
- ns 的 idr 要能查到它
- 号回绕时**新分配一个 struct pid**，于是不会误指新进程（这正是 [[pidfd]] 能补 TOCTOU 的底层原因）

于是错误码分工才成立：**名字查不到 → ENOENT；名字在、对象没了 → ESRCH。** 若 PID 与 task 是同一个东西，这个区分根本做不出来。

### 2.4 查找路径

```c
/* kernel/pid.c:416 */
struct task_struct *find_task_by_pid_ns(pid_t nr, struct pid_namespace *ns)
{
	return pid_task(find_pid_ns(nr, ns), PIDTYPE_PID);
}

/* kernel/pid.c:312 */
struct pid *find_pid_ns(int nr, struct pid_namespace *ns)
{
	return idr_find(&ns->idr, nr);
}
```

6.6 里已经从哈希桶换成了 **IDR**（radix tree），key 就是 `nr`，namespace 直接体现在"查哪个 IDR"上——**字典是独立的，不是一个桶里的比较条件**。这比老的 pid_hash 更干净。

### 2.5 号空间

- `PID_MAX_DEFAULT = 0x8000`（32768，`include/linux/threads.h:28`）
- `PID_MAX_LIMIT = 2^22 = 4194304`
- 本机 `pid_max = 4194304`，`threads-max = 15402`

号空间比线程数大两个数量级，目的是**减缓回绕**。回绕是 `kill` 错进程的根源。

---

## 3. 第三层：投影 —— procfs

### 3.1 定位

procfs 不是"存数据的文件系统"，是**把内核对象按名字投影成字节流的 VFS 适配层**。没有磁盘，没有块设备，read 时现算。

三类节点，来源完全不同：

| 类型 | 例子 | 生成方式 |
|---|---|---|
| 全局静态 | `/proc/meminfo`、`/proc/sys/*` | `proc_create()` 静态注册 |
| per-pid 动态 | `/proc/[pid]/status`、`/maps` | lookup 时 `proc_pid_instantiate()` 现造 |
| per-fd / per-ns | `/proc/[pid]/fdinfo/N`、`/proc/self/ns/net` | 同样动态 |

### 3.2 最关键的一个实现选择

`proc_pid_instantiate()` 把 **`struct pid *`** 放进 `PROC_I(inode)->pid`——不是 task 指针，也不是数字。

这一选择一次性解释三件事：

1. task 死了 inode 还能 open，读的时候才 `get_pid_task()` 失败 → ESRCH；
2. dentry 可长期缓存，不担心 UAF（`struct pid` 有 refcount）；
3. 同一 inode 可服务多个 ns 视角（`struct pid` 里存着所有层的号）。

配套的清理逻辑是 `proc_flush_pid()`（`fs/proc/base.c`），进程被回收时按 `pid->inodes` 链表把相关 dentry 冲掉——注释里明说这只是优化，不保证绝对清空。

### 3.3 一次 read 的数据流

`cat /proc/18742/status`：

```
VFS path walk → procfs dentry/inode
  → inode->i_fop->read / seq_read
  → PROC_I(inode)->pid            ← struct pid *
  → get_pid_task(pid, PIDTYPE_PID)  ← 拿不到 → ESRCH
  → task_lock / rcu_read_lock
  → 读 __state / cred / mm...
  → seq_printf 格式化
  → copy_to_user
```

反向写路径同样直接：`echo 1 > /proc/sys/net/ipv4/ip_forward` → `proc_dointvec_minmax()` 直接写内核全局变量，顺带做范围校验。

### 3.4 为什么需要 seq_file

朴素实现的问题：输出可能几百 KB（`/proc/[pid]/maps`），遍历期间进程可能 fork/exit，链表会变。抱锁遍历到底会长时间阻塞写者；不抱锁会漏项、重复、UAF。

`seq_file` 的解法是**四段式 + 位置游标**：

```c
start(m, pos)    /* 定位到第 pos 项，返回迭代器 */
next(m, v, pos)  /* 前进一项 */
show(m, v)       /* 格式化到缓冲区 */
stop(m, v)       /* 释放迭代器 */
```

每次 `read()` 只填满一页就**放锁返回**，下次带 `ppos` 继续。`pos` 是**逻辑游标不是字节偏移**——这是大输出一致性的关键。

小输出用 `single_open()` 一次填满，省掉四段式开销。**按数据规模选实现**。

### 3.5 为什么用"文件"而不是 syscall

| 好处 | 说明 |
|---|---|
| 零成本可组合 | `cat`/`grep`/`awk`/`sort` 直接能用 |
| 权限复用 VFS | `/proc/sys` 的 root 检查、`/proc/[pid]/mem` 的 `ptrace_may_access()` |
| ns 隔离天然成立 | `/proc` 是挂载点，mount ns 一隔离视图就隔离 |
| 可调试 | 人眼能读，出问题 `cat` 一下 |

代价同样明确：**文本是隐式 ABI**（`/proc/[pid]/stat` 靠数空格定位第 14 项）、**格式化开销**、**无类型**。这三个代价直接催生了 netlink / kernfs / tracefs / [[eBPF]]。

---

## 4. 投影的参数：两个 namespace

### 4.1 它们本身毫无关系

`struct pid_namespace` 和 `struct mnt_namespace` 之间没有任何字段互引。四种组合都成立：

```bash
unshare -p -f --mount-proc   # pid ns + 为它挂 proc
unshare -p -f                # 纯 pid ns
unshare -m                   # 纯 mount ns
```

### 4.2 相遇点：procfs 有两个刚需

- **需求 A：它必须是挂载点** → 必须选 mount ns（决定"看哪一份"）
- **需求 B：`/proc/1234` 的号是相对坐标** → 必须选 pid ns（决定"号是什么意思"）

两件事在同一行代码里完成：

```c
/* fs/proc/root.c:252  proc_init_fs_context() */
ctx->pid_ns = get_pid_ns(task_active_pid_ns(current));

/* fs/proc/root.c:170  proc_fill_super() */
fs_info->pid_ns = get_pid_ns(ctx->pid_ns);
```

而 `task_active_pid_ns()` 的定义揭示了"我是谁"这件事：

```c
/* kernel/pid.c:510 */
struct pid_namespace *task_active_pid_ns(struct task_struct *tsk)
{
	return ns_of_pid(task_pid(tsk));
}

/* include/linux/pid.h:152 */
static inline struct pid_namespace *ns_of_pid(struct pid *pid)
{
	return pid->numbers[pid->level].ns;   /* 我最内层那本字典 */
}
```

挂载那一刻，取的是**挂载者当前所在的最内层 pid ns**，然后固化。

### 4.3 为什么必须固化

dentry 缓存的 key 是 `(superblock, 名字)`。若字典随访问者变化，同一份挂载里的 `/proc/1234` 在不同时刻指向不同进程，**缓存语义直接崩**；还要给所有 `proc_pid_ns()` 使用者加 RCU 防 UAF。

内核选择最简单也最稳的方案（pidns 选项提交说明原话：*procfs 实例创建起来很便宜*）——**想换字典就再 mount 一份，不改已有的**。

```c
/* include/linux/proc_fs.h:243 */
static inline struct pid_namespace *proc_pid_ns(struct super_block *sb)
{
	return proc_sb_info(sb)->pid_ns;   /* 只看 superblock */
}
```

**所有解析路径都走这一个函数，从不看调用者是谁。**

### 4.4 一句话结论

> **pid ns 决定"内容"，mount ns 决定"能不能各有一份内容"。**

只有两者配合，"各看各的"才成立。**容器 = 没有新内核对象，只有新投影参数。**

mount 侧本身的隔离语义见 [[Mount-Namespace深度解析]]。

顺带一个递归点：`/proc/[pid]/ns/*` 本身就在 procfs 里——因此 procfs 同时是"进程视图"和"namespace 视图"的入口。

---

## 5. 故障案例：`nsenter -m` 之后 `ps` 失败

### 5.1 现象

```bash
nsenter -t 18742 -m sh -c "ps -ef"
# Error, do this: mount -t proc proc /proc
```

而**同一条命令里** `ls /proc`、`cat /proc/1/comm` 全部正常。

一个"/proc 没挂"的诊断，出现在"/proc 明明能用"的环境里。这就是问题的入口。

### 5.2 为什么三条路径表现不同

procfs 里名字解析只有三条路，**两条不看调用者，一条要看**：

**① 数字 lookup —— 不看调用者**

```c
/* fs/proc/base.c:3496 */
struct dentry *proc_pid_lookup(struct dentry *dentry, unsigned int flags)
{
	tgid = name_to_int(&dentry->d_name);
	...
	fs_info = proc_sb_info(dentry->d_sb);
	ns = fs_info->pid_ns;                       /* 只用 superblock 的字典 */
	task = find_task_by_pid_ns(tgid, ns);       /* 纯查 IDR */
	...
	result = proc_pid_instantiate(dentry, task, NULL);
```

`find_pid_ns()` 是 `idr_find(&ns->idr, nr)`。**只要对象在字典里就命中，跟你是谁无关。**

所以 `cat /proc/1/comm` 成功。

**② 目录枚举 —— 不看调用者**

```c
/* fs/proc/base.c:3539 */
static struct tgid_iter next_tgid(struct pid_namespace *ns, struct tgid_iter iter)
{
	pid = find_ge_pid(iter.tgid, ns);
	if (pid) {
		iter.tgid = pid_nr_ns(pid, ns);      /* 用 superblock 的字典取号 */
		iter.task = pid_task(pid, PIDTYPE_TGID);
		...
```

遍历的起点是 `ns`，取号用 `pid_nr_ns(pid, ns)`。**全程不看 `current`。**

所以 `ls /proc` 成功。

**③ `/proc/self` —— 唯一要看调用者的一条**

```c
/* fs/proc/self.c:11 */
static const char *proc_self_get_link(struct dentry *dentry,
				      struct inode *inode,
				      struct delayed_call *done)
{
	struct pid_namespace *ns = proc_pid_ns(inode->i_sb);   /* 字典来自 superblock */
	pid_t tgid = task_tgid_nr_ns(current, ns);             /* 但对象是 current */
	char *name;

	if (!tgid)
		return ERR_PTR(-ENOENT);                           /* ← 失败点 */
	...
	sprintf(name, "%u", tgid);
```

注意这行的语义：**它不是查表，而是"当场把调用者翻译成这本字典里的号"。**

翻译函数一路到底：

```c
/* include/linux/sched.h:1635 */
static inline pid_t task_tgid_nr_ns(struct task_struct *tsk, struct pid_namespace *ns)
{
	return __task_pid_nr_ns(tsk, PIDTYPE_TGID, ns);
}

/* kernel/pid.c:495 */
pid_t __task_pid_nr_ns(struct task_struct *task, enum pid_type type,
			struct pid_namespace *ns)
{
	rcu_read_lock();
	if (!ns)
		ns = task_active_pid_ns(current);
	nr = pid_nr_ns(rcu_dereference(*task_pid_ptr(task, type)), ns);
	rcu_read_unlock();
	return nr;
}

/* kernel/pid.c:475 */
pid_t pid_nr_ns(struct pid *pid, struct pid_namespace *ns)
{
	struct upid *upid;
	pid_t nr = 0;

	if (pid && ns && ns->level <= pid->level) {   /* ← 判据 */
		upid = &pid->numbers[ns->level];
		if (upid->ns == ns)
			nr = upid->nr;
	}
	return nr;                                     /* 0 = "不存在" */
}
```

### 5.3 一次翻译的两道门

```c
if (ns->level <= pid->level)      /* 门 1：层次关系 */
if (upid->ns == ns)               /* 门 2：身份关系 */
```

**门 1 的含义：只有"我的层级 ≥ 你的层级"才可能被你看得见。** 祖先（level 0）永远能翻译后代（level 1）；后代永远翻译不了祖先。

**门 2 的含义：即使层级够，也必须正好是这一本。** 兄弟 namespace 互不可见。

两道门合起来给出完整的可见性规则：**只有祖先链上才可见。**

### 5.4 回到现场

```
nsenter -m           →  setns(CLONE_NEWNS)：换了挂载表，/proc 是容器那份
                        superblock 里的 pid_ns = 容器 ns（level 1）
                        ↑ 字典已确定

但没 -p              →  current 仍在宿主 ns，它的 struct pid 的 level = 0
                        ↑ 站位没变
```

代入判据：

```c
ns->level (1) <= pid->level (0)   /* false → nr = 0 */
```

`proc_self_get_link()` 拿到 `tgid == 0`，走 `return ERR_PTR(-ENOENT)`。

**于是：字典是容器的，人是宿主的，翻译结果为空，`/proc/self` 表现为"不存在"。**

这跟 `hidepid=invisible` 的处理方式一致：**看不见 == 不存在**，不泄露"这里其实有个进程"。

### 5.5 为什么 `ps` 会误诊

`ps`（libproc2）启动第一件事是 `open("/proc/self")`——它需要知道"我在哪"。

`self` 恰好是三条路里唯一回头看你的一条。于是"你站在镜头外"立刻暴露，返回 ENOENT；而 libproc2 把 ENOENT 解释成"procfs 不可用"，打印那句 `Error, do this: mount -t proc proc /proc`。

**提示词与真实病因完全对不上**：它以为 `/proc` 没挂，其实 `/proc` 挂得好好的，只是**这本字典里没有你**。

### 5.6 那句提示为什么是错的，且错得有代价

`mount -t proc proc /proc` 会建**新 superblock**，而新 superblock 的字典取的是：

```c
/* fs/proc/root.c:252 */
ctx->pid_ns = get_pid_ns(task_active_pid_ns(current));
```

**执行 mount 的那个人**的 active pid ns。

你只 `-m` 没 `-p`，所以执行 mount 的仍是宿主 ns 的你 → 新 `/proc` 是**宿主视图**。

结果是：**ps 不报错了，但列出来的是宿主的进程。症状消失，问题原地不动。**

更糟的一层：如果那个 mount ns 与容器内其他进程共享，这一步等于**替容器把 `/proc` 换成了宿主视角**，容器里所有进程都会跟着看到宿主进程号。这不是"显示不对"，是真正的越界泄露。

### 5.7 正确解法

**首选：把站位也对齐**

```bash
nsenter -t 18742 -m -p -- sh -c 'ps -ef'
```

`setns(CLONE_NEWPID)` 只对**之后 fork 的子进程**生效（内核里它改的是 `nsproxy->pid_ns_for_children`，见 `kernel/nsproxy.c:408`；`kernel/pid_namespace.c:400` 还限制只能进"当前 active ns 或它的子 ns"）。所以 nsenter 自己还在老 ns，进去的 `sh` 和 `ps` 才在新 ns——这正是我们要的语义。

进入后 `current` 变得可翻译，容器自己的 `/proc` 原封不动。

**只想确认病因：**

```bash
nsenter -t 18742 -m sh -c 'ls /proc | head; readlink /proc/self'
```

**前者成功、后者失败**，这一对结果就是本症的判别式。再对比 `readlink /proc/self/ns/pid` 与 `readlink /proc/18742/ns/pid`。

**确实进不去 pid ns 时**：让 mount 发生在对的字典里——先 `-p` 再 mount，或用 `-o pidns=` 显式指定。单纯在宿主 ns 里 remount，永远只能得到宿主视图。

> 注意 `--mount-proc` 能"顺手修好"是因为它**同时做了两件事**：进新 pid ns，然后在里面挂一份新 `/proc`（字典取执行 mount 者的 ns）——它正是在利用第 4 节那层关系。

---

## 6. 错误码与可见性

| 错误码 | 含义 | 触发点 |
|---|---|---|
| **ENOENT** | 名字不在这本字典里 | `pid_nr_ns()` 返回 0；`ns->level <= pid->level` 不成立 |
| **ESRCH** | 名字在，对象没了 | `get_pid_task()` 失败 |
| 静默跳过 | 祖先不可见 / 兄弟不可见 | 目录枚举里的 `pid_nr_ns()` 返回 0 |

**可见性规则（完整版）**：

```
ancestor ns  →  can see descendant      （level 小 → level 大）
descendant ns →  cannot see ancestor    （level 大 → level 小）
sibling ns   →  cannot see each other   （门 2：upid->ns != ns）
```

一句话：**只有祖先链上才可见。**

---

## 7. 典型场景：这套设计解决了什么

### 7.1 进程查看

`ps -ef` 的流程：遍历 `/proc` 数字目录 → 读 `stat`/`status` → 解析文本 → 按 PPID 建树。

**解决的是"零特权枚举"**：不需要 ioctl，不需要 root，`/proc` 可读就能列全部进程。

**容器里 `ps` 只看到自己**，不需要任何过滤逻辑——**视图由挂载决定**，不是由代码过滤决定。

代价是慢：每进程两三个 open。`procps` 用 `/proc/N/task`、`/proc/stat` 批量读缓解，本质未变。

### 7.2 调试

| 文件 | 作用 |
|---|---|
| `/proc/[pid]/mem` | 读写目标地址空间（配合 `PTRACE_ATTACH`） |
| `/proc/[pid]/maps` | ASLR 后的实际映射，gdb 定位符号 |
| `/proc/[pid]/syscall` | 当前阻塞在哪个 syscall |
| `/proc/[pid]/stack` | 内核栈回溯（需 root，会泄露内核地址） |
| `/proc/[pid]/wchan` | 睡在哪个内核函数 |
| `/proc/[pid]/fd/` | 打开的文件，`lsof` 的数据源 |

**解决的是"外部可观测性"**：调试器不需要被调试进程配合。跟踪关系挂在 `task_struct` 上（`ptrace_entry`），是对象的一等属性，不是调试器私有结构。

### 7.3 监控

`/proc/stat`、`/proc/loadavg`、`/proc/meminfo`、`/proc/diskstats`、`/proc/[pid]/io`、`/proc/[pid]/schedstat`——node_exporter / collectd / sar 全靠这些。

**解决的是"无 agent 的通用采集"**：任何语言、任何工具，能读文件就能采。

代价是**采样而非事件**（两次读之间的峰值会丢），这就是 [[eBPF]] 后来切入监控的切口。各观测手段的取舍对比见 [[linux内核观测技术对比]]。

### 7.4 资源管理

| 文件 | 用途 |
|---|---|
| `/proc/[pid]/cgroup` | 查进程属于哪些 cgroup |
| `/proc/[pid]/oom_score_adj` | 调 OOM 优先级 |
| `/proc/[pid]/limits` | 读 rlimit |
| `/proc/[pid]/clear_refs` | 清 page 的 referenced 位 |
| `/proc/sys/vm/*` | 直接调内核参数 |

**解决的是"策略与机制分离"**：内核提供投影，管理员用 shell 组合策略。cgroup v2 改用 kernfs，正是文本接口在"高频写 + 结构化层级"下不够用的结果——**kernfs 是 procfs 思路的结构化升级版**。

### 7.5 容器

```
pid namespace   → 决定 struct pid 有几层号
mount namespace → 决定 /proc 这份投影固定在哪个 ns
task_struct     → 被投影的对象，跨 ns 唯一
```

**同一份内核、同一批 task_struct，在宿主和容器里呈现两套互不可见的视图。** 这就是"容器不是虚拟机"的最底层解释。

---

## 8. 权衡与演进

**四个好**

1. 一个对象模型（进程/线程统一，单条代码路径）
2. 名字与对象分离（`struct pid` 可持有，撑起 wait / pidfd / inode 缓存）
3. 投影与对象分离（可挂多份、可按 ns 隔离，容器隔离是副产品而非专门设计）
4. 文本接口（可组合、可调试、零依赖）

**四个差**

1. 文本是隐式 ABI（字段顺序改不得）
2. 轮询而非事件（采样损失 + 采集开销）
3. PID 复用（`kill(pid)` 有 TOCTOU）
4. inode 缓存放大（大规模进程下 dentry 吃内存，故有 `hidepid` 和 shrinker）

**演进：每个新机制都在补一个具体的洞**

| 新机制 | 补的洞 |
|---|---|
| netlink | 文本无类型 → 结构化 |
| kernfs | cgroup 高频写 + 层级 |
| [[pidfd]] | PID 复用的 TOCTOU：名字 → 句柄 |
| [[eBPF]] | 轮询 → 事件订阅 |

---

## 9. 复习自测

1. 为什么 `task->pid` 不能用于跨 ns 比较？它存的是哪一层的号？
2. `struct pid` 为什么必须活得比 `task_struct` 久？举三个受益者。
3. `/proc/self` 和 `/proc/1` 在失败行为上为什么不同？
4. `pid_nr_ns()` 的两道判据分别挡住了什么？
5. 为什么 pid ns 只能在 mount 时固化，而不能运行期改？
6. `mount -t proc proc /proc` 为什么"修好症状却没修好问题"？

---

## 附：源码索引（`/data/linux-6.6.117`）

| 内容 | 位置 |
|---|---|
| `struct pid` / `struct upid` | `include/linux/pid.h:55-74` |
| `pid_nr()` 取 `numbers[0]` | `include/linux/pid.h:182` |
| `ns_of_pid()` 取 `numbers[level].ns` | `include/linux/pid.h:152` |
| `MAX_PID_NS_LEVEL = 32` | `include/linux/pid_namespace.h:15` |
| `pid_nr_ns()` 两道判据 | `kernel/pid.c:475` |
| `__task_pid_nr_ns()` | `kernel/pid.c:495` |
| `task_active_pid_ns()` | `kernel/pid.c:510` |
| `find_pid_ns()` → `idr_find` | `kernel/pid.c:312` |
| `find_task_by_pid_ns()` | `kernel/pid.c:416` |
| `alloc_pid()` 逐层编号 | `kernel/pid.c:190` |
| `create_pid_namespace()` level | `kernel/pid_namespace.c:76` |
| setns 只能进 active 或其子 ns | `kernel/pid_namespace.c:400` |
| setns 改 `pid_ns_for_children` | `kernel/nsproxy.c:408` |
| `p->pid = pid_nr(pid)` | `kernel/fork.c:2570` |
| proc 挂载取 active pid ns | `fs/proc/root.c:252` |
| `fs_info->pid_ns` 固化 | `fs/proc/root.c:170` |
| `proc_pid_ns()` | `include/linux/proc_fs.h:243` |
| `/proc/self` 解析 | `fs/proc/self.c:11` |
| `/proc/thread-self` 解析 | `fs/proc/thread_self.c:11` |
| 数字 lookup | `fs/proc/base.c:3496` |
| 目录枚举 `next_tgid()` | `fs/proc/base.c:3539` |
| `proc_pid_instantiate()` | `fs/proc/base.c` |
| `proc_flush_pid()` | `fs/proc/base.c` |
| `PID_MAX_DEFAULT` | `include/linux/threads.h:28` |

---

**一句话收尾：task_struct 是对象，struct pid 是名字（还是分层坐标），procfs 是按名投影。三者之间那条数据流本质是一次翻译——`名字 → namespace → struct pid → task_struct → 文本`；每一次翻译失败都会变成一个具体的错误码，而错误码的分工，就是这套设计严谨性的最好证明。**
