# What is Dependency Injection?

_Is a set of software design principles and patterns that enables you to develop loosely coupled code._

# How to explain Dependency Injection to 5-year old?

_When you go and get things out of the refrigerator for yourself, you can cause problems. You might leave the door open, you might get somethings Mommy or Daddy doesn't want you to have. You might even be looking for something we don't even have or which has expired._

_What you should be doing is stating a need, "I need something to drink with lunch," and then we will make you have something when sit down to eat._

In DI terminology, we often talk about service and components.

Service is typically an Abstraction.

An implementation of an Abstraction is often called a components. 

To learn about DI, you must first understand its purpose.

# Writing maintainable code

The purpose of most programing techniques is to deliver working software as efficiently as possible. One aspect of that is to write maintainable code.

An excellent way to make code more maintainable is through loose coupling.

Program to an interface, not on implementation.

Loose coupling makes code extensible, and extensibility makes it maintainable.

# Understanding the purpose of DI

DI enables loose coupling, and loose coupling makes code more maintainable. 
Software developments is still a rather new profession, so in many ways we're still figuring out how to implement good architecture.

# Checking into a cheap hotel ( Explain software design to non-technical people)

If you're staying at a cheap hotel, you might encounter a sight like the one in figure 1.3.
Here, the hotel has kindly provided a hair dryer for your convenience, but apparently they don't trust you to leave the hair dryer for the next guess: the appliance is directly attached to the wall outlet. The hotel management decided that the cost of replacing stolen hair dryers is high enough to justify what's otherwise an obviously inferior implementation.

What happens when the hair dryer stops working? The hotel has to call in a skilled professional. To fix the hardwired hair dryer, the power to the room will have to be cut, rendering it temporarily useless. Then, the technician must use special tool to disconnect the hair dryer and replace it with a new one.
This is how you would approach working with tightly coupled code. In this scenario, the hair dryer is tightly coupled to the wall, and you can 't easily modify one without impacting the other.

<img src="https://user-images.githubusercontent.com/805764/236630196-78255197-d0f1-4299-b0e9-c7d83223dee8.png" 
     width="200" 
     height="200" 
/>
[1.3]
# Comparing electrical wiring to Design Patterns
 
Usually, we don't wire electrical appliances together by attaching the cable directly to the wall. Instead, as in 1.4, we use plugs and sockets. A socket defines a shape that the plug must match.

In an analogy to software design, the sockets is an interface, and the plug with its appliance is an implementation. This means that the room( the application) has one or more (hopefully) more sockets, and the users of the room (the developers) can plug in appliances as they please, potentially even a customer-supplied hair dryer.

In contrast to the hardwired hair dryer, plugs and sockets define a loosely coupled model for connecting electrical appliances.

<img src="https://user-images.githubusercontent.com/805764/236634138-f2053b54-69cb-4166-854f-f7a61b17f2ed.png" 
     width="200" 
     height="200"
/>
[1.4]

