# Real-Time Chat App 💬

A real-time chat application built with Java Spring Boot and WebSocket technology. Multiple users can join the chat room and exchange messages instantly without page refresh.

## Demo

![Chat App Demo](demo.png)

## Features

- Real-time messaging with WebSocket & STOMP protocol
- Multiple users can chat simultaneously
- Join/leave notifications
- Clean and modern dark UI
- No page refresh needed

## Tech Stack

- **Backend:** Java 21, Spring Boot 3.5, WebSocket, STOMP
- **Frontend:** HTML5, CSS3, JavaScript
- **Libraries:** SockJS, STOMP.js


```


## Architecture

```
Client (Browser)
    ↕ WebSocket / STOMP
Spring Boot Server
    ↕ Message Broker
All Connected Clients
```
