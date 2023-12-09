1. Install docker, follow https://docs.docker.com/engine/install/linux-postinstall/ to enable autostart.
2. Install nginx
3. (optional) Install ufw, and enable SSH & Nginx traffic
4. (optional) Install fail2ban
5. copy the config, remove the ssl parts - those will be updated automatically in the next steps.
6. setup certificates - follow https://letsencrypt.org/getting-started/
7. enable i2c, update udev rules to allow access to the i2c to everyone
8. add .env file with the correct env overrides.