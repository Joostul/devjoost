+++
title = 'Getting Started with Local AI'
date = 2024-05-22
draft = false
categories = ['Development','AI','Privacy']
series = ['Local AI']
tags = ['Ollama','OpenWebUI','LLM','Privacy','Selfhosting','Software']
+++
Introduction

The definition of a local AI agent is straight forward; it is an artificial intelligence model that you run on your own computer.
In the context of development, running an AI agent locally means you do not rely on a cloud service to answer your questions.
In my case, I wanted to experiment with AI technology without sending my personal data to a third party.
I wanted to understand the technology and thus set up a few tools on my local machine.
Why should I want a local AI agent?

As mentioned, in your local AI setup you can experiment with AI without worrying about privacy or monthly API costs.
It can very easily become a place that is constantly growing and expanding based on learning what other models are possible.
For example, I had never heard about running a model locally before this year.
I am also running a system called Open WebUI (self-hosted instructions here), so we can chat with our favorite models and even use features like code generation.
Another very useful addition is a local library which is accessible to any project in the house using local file systems.
What hardware should I use?

You can use any hardware that you want.
Anything from an old PC or laptop that you have lying around, to a dedicated NVIDIA GPU or a single Raspberry Pi 4 (though slower).
The fun part of a local AI setup is that you can start with a small model and add or replace GPU parts as you go.
 
 
What else can I do with it?

Since an AI model is just math on your machine, you can do just about anything on it.
That said, some common scenarios are:

    Generating text for creative writing or emails.
    Writing and fixing code, for example, a Python script for an automation task.
    Translating documents between languages instantly without internet.
    Get experience with different frameworks like Docker or Linux command lines to optimize performance.
    Run agents that automate research, for example summarizing long documents.
    Host a private instance for you or anyone else in the office to use.
    Secure your data by not storing it on servers outside your control.

There are many more use cases and a good place to check if you want a comprehensive list is the awesome selfhosted GitHub page.
How do I set this all up?

You can use any machine you want; most things are possible on most operating systems.
When you are using a Linux or macOS computer, you can install the Ollama binary and start running models.
This might be an advisable first step if you are not in the IT space or don't know what a model file is.

For example, to run a model, you simply need to use the command:
ollama run llama3.2

However, for Windows users, especially if you are a little bit more familiar with Docker, I would advise using a container setup for Open WebUI.

I am currently using Docker for my local setup so look forward to future posts on that topic.
Have fun and don't be afraid!