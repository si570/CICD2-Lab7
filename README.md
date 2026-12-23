
 What is the difference between a producer, a queue and a consumer? 

 A producer publishes messages; a queue holds them until they are delivered; a consumer receives and processes them. In this project, the FastAPI endpoint is the producer and the worker is the consumer.

 When the worker was stopped, why did the Ready count increase? 

 Published orders remain queued and ready because no consumer is available to receive them.

 What changed in RabbitMQ Management while the worker was processing a message?

 The message showed as Unacknowledged rather than Ready. It returns to the queue only after acknowledgment or if the consumer connection closes before acknowledging.

 What does HTTP 202 Accepted tell the client, and what does it not guarantee?

It means the request was accepted for asynchronous processing, not that processing has completed or is guaranteed to succeed. This endpoint currently responds with HTTP 200 after publishing the message; it does not use 202.

 Why is `await` useful when a FastAPI endpoint communicates with RabbitMQ?

 Waiting for RabbitMQ's network operations yields control to the event loop, allowing it to run other tasks instead of blocking the server while the network responds.

 What changed when you set `prefetch_count=2`? Did the worker actually process two orders at the same time?  

 RabbitMQ can deliver up to two unacknowledged messages to a consumer. This worker still processes them sequentially: it finishes each message's processing block before reading the next.

 With two consumers using `prefetch_count=1`, what did the Consumers and Unacknowledged counts show? 

 Management shows two consumers. If both are processing, each can hold one unacknowledged message, so the Unacknowledged count can reach two.

 What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice? 

 RabbitMQ requeues the unacknowledged order for redelivery. A message may be delivered twice if the worker processed it but stopped before its acknowledgment reached RabbitMQ; the broker cannot know that processing already happened.

 In your own words, what does an event loop do while an async function is awaiting a network operation? 
  
 The event loop pauses the coroutine waiting on the network and runs other ready tasks. When the I/O completes, it resumes that coroutine.

 1. What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?
Answer: Two consumers sharing one queue divide the messages between them, so each message is processed by one consumer. With a fanout exchange, each separate subscriber queue receives a copy of every message.

2. When Analytics was stopped, what happened to its Ready count and to Notification processing?
Answer: The Analytics Ready count increased because messages were waiting to be processed. Notification continued processing normally because it had its own separate queue.

3. What is the difference between order.* and order.#? Give an example that matches one but not the other.
Answer: order.* matches exactly one word after order, while order.# matches zero or more words. For example, order.eu.created matches order.# but not order.*.

4. Why did the event_listener.py program work for different queues without new Python code?
Answer: Because the queue name was configurable, allowing the same Python program to listen to different queues without changing the code.

5. What is a poison message, and why does dead lettering require a configured route?
Answer: A poison message is a message that repeatedly fails processing. Dead lettering requires a configured route so RabbitMQ knows where to send failed messages, usually through a dead-letter exchange (DLX).
