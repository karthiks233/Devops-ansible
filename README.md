## Project Overview

This project is a test pilot to view how Ansible works

## Stack

Ansible
Bash
AWS

## Runthrough

Here, I have configured Ansible to connect to my remote instance(AWS EC2), install utilities(
unzip, fail2ban, git, curl)

I have 4 roles (app, nginx, base, ssh) where each play a seperate part in the system.

App - Copies zipped file into the hosting location within Nginx
Base - Installs all utilities
Nginx - Install and Deploy Nginx
Ssh - Adds a SSH public key into my server

## Project

URL: https://roadmap.sh/projects/configuration-management
