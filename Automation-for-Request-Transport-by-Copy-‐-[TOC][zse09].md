These days, I'm working on a new form layout using Adobe Forms. I don’t know about you, but I’m terrible at visual design when it comes to forms. To make things worse, there isn’t enough data in the Development System for proper unit testing, forcing me to manually copy and transport requests multiple times.

I’m not sure if this is a common problem, but I decided to write a simple piece of code to make my life easier.

Here’s a simple report that filters open tasks assigned to your user:

![image](https://github.com/user-attachments/assets/868303eb-04bd-4592-8fc5-c206a2fc4335)

When you execute this task, the program creates a new TOC with the same name as the original request:

![image](https://github.com/user-attachments/assets/1cd5309f-fed5-4b67-afca-4932f9362844)

After that, you can release the TOC to the next system in CTS+. Additionally, the task in the original request will also be released, ensuring a better version of the object.

![image](https://github.com/user-attachments/assets/f3a4761b-f3ff-456f-aa21-5f73647fe154)

[https://github.com/fantinatto/ABAP/blob/main/TOC%20-%20Transporte%20of%20Copy/zse09](ABAP Code: TOC - Transporte of Copy)
