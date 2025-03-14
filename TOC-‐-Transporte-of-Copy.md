These days, I'm working on a new form layout using Adobe Forms. I don’t know about you, but I’m terrible at visual design when it comes to forms. To make things worse, there isn’t enough data in the Development System for proper unit testing, forcing me to manually copy and transport requests multiple times.

I’m not sure if this is a common problem, but I decided to write a simple piece of code to make my life easier.

Here’s a simple report that filters open tasks assigned to your user:

![image](https://github.com/user-attachments/assets/e658cad9-02f6-41c0-873c-db105218170e)


When you execute this task, the program creates a new TOC with the same name as the original request:

![image](https://github.com/user-attachments/assets/1b919e0a-40af-4d2b-9a14-ab7f0686e32d)


After that, you can release the TOC to the next system in CTS+. Additionally, the task in the original request will also be released, ensuring a better version of the object.

![image](https://github.com/user-attachments/assets/de73ce20-f110-446a-94e9-7d29abffb8a1)


[https://github.com/fantinatto/ABAP/blob/main/TOC%20-%20Transporte%20of%20Copy/zse09](ABAP Code - TOC)

