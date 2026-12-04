# Linux User and Group Management

## Project Overview

This project focuses on user and group administration in a Linux environment.

The objective is to understand how Linux manages user accounts, group memberships, file ownership, and administrative privileges.

## Objectives

- Understand how to create and remove user accounts.
- Manage primary and supplementary groups.
- Learn how to modify user account information.
- Understand account locking.
- Change file and directory ownership.
- Practice administrative commands using `sudo`.

## Commands and Tools

### User Management

| Command | Description |
|---|---|
| `useradd` | Creates a new user account. |
| `userdel -r` | Removes a user account and its home directory. |

### Group Management

| Command | Description |
|---|---|
| `usermod -g` | Changes the primary group. |
| `usermod -G` | Sets supplementary groups. |
| `usermod -aG` | Adds supplementary groups without replacing existing memberships. |

### Additional Commands Studied

| Command | Description |
|---|---|
| `usermod -d` | Changes the user's home directory path. |
| `usermod -l` | Changes the user's login name. |
| `usermod -L` | Locks a user's password. |

### File Ownership and Administrative Privileges

| Command | Description |
|---|---|
| `chown` | Changes file or directory ownership. |
| `sudo` | Executes commands with elevated privileges when authorized. |

## Practical Activities

During the lab, I practiced creating a user, modifying group memberships, changing file ownership, and removing a user account.

The activity also provided opportunities to analyze command-line error messages and understand how Linux responds to incorrect commands or operations involving accounts that no longer exist.

## Errors and Troubleshooting

During the exercise, some commands returned error messages.

Instead of ignoring these messages, I used them as learning opportunities to understand command syntax, group configuration, file paths, and user account management.

The original laboratory screenshot is included as evidence of the practical activity.

## Skills Demonstrated

- Linux User Administration
- Group Management
- Account Management
- File Ownership
- Privilege Management
- Linux Command Line
- Basic Troubleshooting

## What I Learned

This activity helped me understand how Linux user accounts and groups are managed. I also gained practical experience using administrative commands, changing file ownership, and interpreting terminal error messages.

## Project Type

Educational lab exercise — Google Cybersecurity Certificate.
