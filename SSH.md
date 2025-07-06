### Add public ssh key to remote server
- `cat ~/.ssh/SSH-KEY.pub | ssh USER@HOST -p 62266 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`