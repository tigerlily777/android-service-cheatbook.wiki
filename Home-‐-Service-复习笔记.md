这是Android Service 最强笔记。
只写人话，只写能看懂的句子。

# Table of contents
1. [1️⃣ 什么是 Service？](#introduction)
2. [2️⃣ Service 分类](#category)
    1. [Sub paragraph](#subparagraph1)
3. [Another paragraph](#paragraph2)
4. Handler 速成 

## 1️⃣ 什么是 Service？ <a name="introduction"></a>
### ✅ Service 是 Android 四大组件之一。
（Activity / Service / BroadcastReceiver / ContentProvider）
一句话总结：

Service 是在后台长时间执行任务的 Android 组件，没有界面。

### 为什么需要 Service？

比如这些情况：
	• 播放音乐时，用户切到别的 App，音乐还要继续放 🎵
	• 使用导航 App，屏幕锁定后仍能持续定位 🧭
	• 云端同步，比如备份照片 ☁️

这些任务如果放在 Activity 里，Activity一关掉，任务就没了。
所以需要用 Service —— 让任务独立于界面，在后台继续运行。

⸻

## 2️⃣ Service 分类 <a name="category"></a>
| 类型               | 描述                                       | 示例                         |
| ------------------ | ------------------------------------------ | ---------------------------- |
| Foreground Service | 用户知道它在运行（通知栏有通知）            | 导航 App、音乐播放器         |
| Background Service | 用户不可见的后台执行                        | 自动同步                     |
| Bound Service      | 允许其他应用或组件绑定到这个 Service 上交互 | 音乐播放管理器（比如控制播放暂停） |

## 3️⃣ Service 的生命周期（基础版）

你需要知道，Service 也是有生命周期方法的，常用这三个：
| 方法           | 作用                                             |
| --------------- | ------------------------------------------------ |
| `onCreate()`    | 第一次创建时调用（只调用一次）                   |
| `onStartCommand()` | 每次通过 `startService()` 调用时执行主要逻辑     |
| `onDestroy()`   | `Service` 被销毁时调用（比如手动停止或者系统回收） |

startService() → onCreate() → onStartCommand() → ... → onDestroy()

另外对于 Bound Service，还有：
	•	onBind()
	•	onUnbind()

## Another paragraph <a name="paragraph2"></a>
The second paragraph text
