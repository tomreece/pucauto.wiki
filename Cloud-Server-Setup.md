1. I used Ubuntu 14.04 servers from RackSpace. Alternatives include Amazon Web Services, Azure, and Linode.
1. `apt-get update` to fetch the most recent list of available packages
1. `apt-get install firefox xvfb tmux git python-pip htop ncdu emacs` to install dependencies and useful server maintenance tools
1. `git clone https://github.com/tomreece/pucauto.git` to clone this repository
1. `cd pucauto`
1. `pip install -r requirements.txt`
1. `cp config.example.json config.json`
1. `emacs -nw config.json` and enter credentials, min_value, hours_to_run, etc
1. `ctrl + x ctrl + s` to save then `ctrl + x ctrl + c` to quit emacs
1. `Xvfb :99 -ac &` to start Xvfb in the background
1. `tmux` to start a tmux session which will continue to run when you disconnect from the server
1. In the `tmux` session, run `export DISPLAY=:99` so Firefox knows which Xvfb display to use
1. `./startup.sh` to start Pucauto
1. `ctrl + b then press d` to detach from the tmux session (it will continue to run)
1. You can now exit your ssh session to the server.
1. When you reconnect to the server later, `tmux at` to re-attach to the tmux session you started earlier and Pucauto will still be running.