+++
date = '2026-12-02T14:16:15+01:00'
draft = false 
title = 'THCON2026 - XssInTheWeb - WriteUp'
summary = '2026 THCON Web challenge writeup'
+++

# THCON 2026 Challenge writeup XSS-In-The-Web

Hey :D, this is my first writeup, feel free to message me if you find anything unclear. 
I developped this small challenge for the 2026 THCON CTF stay tuned.

## First contact : Recon

When we first get on the application, we can identify 4 endpoints.

`http://127.0.0.1:5000/` : GET parameter :  `id` can be sent through the form

![alt text](image.png)

`http://127.0.0.1:5000/login` : 

![alt text](image-1.png)

`http://127.0.0.1:5000/view-results` : 

![alt text](image-2.png)

and `http://127.0.0.1:5000/dashboard` which is not yet accessible as it redirects to login 

As this challenge is not recon oriented we do not need to dig any further yet and we can start the exploitation process. 

## The Web application behavior
After playing a little with the web app, we can see that the form on the index page does not show any output. However it sends an id parameter which will be stored on the server side and the results will be shown onthe `view-result` endpoint. (Challenge designer note : this was a small trick to make the challenge a little harder using basic sqlmap commands without making it really different from a manual exploitation PoV)

## Identifying the vulnerability : First exploitation point
Sending a simple malicious SQL payload `id=1'` is enough to get an `SQL ERROR` on the `view-result` endpoint.
![alt text](image-3.png)

## Exploiting the SQLi 
Our goal here (according to the challenge description) is to get admin access. In order to achieve that we will try to get the database content, in order to get the administator credentials. 
