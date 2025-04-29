Here are some questions to test if you understand handler/HandlerThread, Looper, MessageQueue, etc.

✅ Q1. 判断题

主线程默认就有 Looper 和 MessageQueue，不需要我们手动调用 Looper.prepare()。

⸻

✅ Q2. 判断题

每一个线程在创建之后都自动有 Looper。

⸻

✅ Q3. 简答题

你如何创建一个能定时执行任务的子线程（HandlerThread）并安排任务？写出关键代码步骤。

⸻

✅ Q4. 简答题

Handler.post 和 Handler.postDelayed 的区别？

⸻

✅ Q5. 判断题

如果我用 Handler.postDelayed() 安排任务，一旦 Activity 销毁，任务就会自动被取消。

⸻

✅ Q6. 简答题

你如何避免内存泄漏（leak）或者任务残留？

⸻

✅ Q7. 应用题

我有一个 Handler 和一个 Runnable，如何取消这个 Runnable 的执行？

⸻

✅ Q8. 简答题

为什么要使用 HandlerThread，而不是每次都 new Thread 去跑任务？

⸻

✅ Q9. 判断题

Handler 只能发送 Runnable，不能发送 Message。

⸻

✅ Q10. 简答题

请用一句话解释什么是 Looper，它的作用是什么？
