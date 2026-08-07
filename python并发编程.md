
---
## 1、什么是CPU密集型计算、IO密集型计算？

**CPU密集型（CPU-bound）**：
CPU密集型也叫计算密集型，是指I/O在很短的时间就可以完成，CPU需要大量的计算和处理，特点是CPU占用率相当高。\
例如：压缩解压缩、加密解密、正则表达式搜索。

**IO密集型（I/O bound）**：
IO密集型指的是系统运作大部分的状况是CPU在等I/O（硬盘/内存）的读/写操作，CPU占用率仍然较低。 \
例如：文件处理程序、网络爬虫程序、读写数据库程序。

---

## 2、多线程、多进程、多协程的对比


####  多进程 Process（multiprocessing）
- 优点：可以利用多核CPU**并行运算**
- 缺点：占用资源最多、可启动数目比线程少
- 适用于：**CPU密集型计算**


####  多线程 Thread（threading）
- 优点：相比进程，更轻量级、占用资源少
- 缺点：
  - 相比进程：多线程只能并发执行，不能利用多CPU（GIL）
  - 相比协程：启动数目有限制，占用内存资源，有线程切换开销
- 适用于：**IO密集型计算**、同时运行的任务数目要求不多

####  多协程 Coroutine（asyncio）
- 优点：内存开销最少、启动协程数量最多
- 缺点：支持的库有限制（aiohttp vs requests）、代码实现复杂
- 适用于：**IO密集型计算**、需要超多任务运行、但有现成库支持的场景

> 一个进程中可以启动N个线程
> 一个线程中可以启动N个协程

---
## 3.多线程

queue.Queue 是 Python 标准库中用于实现线程 安全队列的一个类。
它通常用于在多个线程之间安全地交换和管理数据，是解决多线程编程中生产者-消费者问题的核心工具。



---


## 4.线程安全问题及解决方案
线程安全指某个函数、函数库在多线程环境中被调用时，能够正确地处理多个线程之间的共享变量，使程序功能正确完成。

由于线程的执行随时会发 生切换，就造成了不可预料的结果，出现线程不安全

用Lock解决线程安全问题 
> 使用多线程加速，但可能出现安全问题，因此在部分上锁，保证安全和速度

---
## 5.线程池

线程池的原理：   
新建线程系统需要分配资源、终止线程系统需要回收资源如果可以重用线程，则可以减去新建/终止的开销

ThreadPoolExecutor的使用语法：  
from concurrent.futures import ThreadPoolExecutor, as_completed


### 用法 1：map 函数，很简单  
注意：map 的结果和入参是顺序对应的

    with ThreadPoolExecutor() as pool:
        results = pool.map(craw, urls)
        for result in results:
            print(result)



### 用法 2：future 模式，更强大  
注意：如果用as_completed，返回顺序是不定的

    with ThreadPoolExecutor() as pool:  
        futures = [ pool.submit(craw, url) for url in urls ]

        # 按提交顺序获取结果
        for future in futures:
          print(future.result())

        # 按完成顺序获取结果
        for future in as_completed(futures):
          print(future.result())

 
## 6.多进程  

`multiprocessing` 模块就是 Python 为了解决 GIL 缺陷引入的一个模块，原理是用多进程在多 CPU 上并行执行。

### 2、多进程 multiprocessing 知识梳理（对比多线程 threading）
[表格](Picture/img.png)
