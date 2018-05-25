Welcome to the Akeso wiki!

Akeso is a Platform for Testing Secure Coding/Config  
  
The goal of this project is to test users abilities to find and fix vulnerabilities in code within a CTF style framework.  

The platform provides users with account on a hosted Gitlab CE instance. To solve the challenges users will make a private fork of the challenge repository and will be able to make commits to the code from there. Every commit that the user makes will run through some checks on Gitlab's CI/CD tool. The checks are passed to a backend tool that makes sure the service being tested still works correctly and that the code is still not exploitable. If the users code passes all of the checks a flag will be output at the bottom of the CI/CD output that can be found by clicking CI/CD->Jobs->Status Bar.
  
An example implementation can be found at https://ctf.tamu.edu under the Secure Coding/Config challenges.