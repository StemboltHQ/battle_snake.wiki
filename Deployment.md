```sh
MIX_ENV=prod mix compile, phoenix.digest, release
# ... test your release locally
scp _build/prod/rel/battle_snake/releases/2.0.0/battle_snake.tar.gz battlesnake:/tmp/
# ... extract on the server
ssh ...
cd ~deploy/
mkdir ./battle_snake
cp /tmp/battle_snake.tar.gz ./battle_snake/
cd ./batle_snake
tar -xvf battle_snake.tar.gz
```

Install the unit for systemd

```config
[Unit]
Description=Battle Snake
After=network.target

[Service]
Type=simple
User=deploy
Group=deploy
WorkingDirectory=/home/deploy/battle_snake
ExecStart=/home/deploy/battle_snake/bin/battle_snake start
ExecStop=/home/deploy/battle_snake/bin/battle_snake stop
Restart=on-failure
RemainAfterExit=yes
RestartSec=5
Environment=PORT=8080
Environment=HOST=battlesnake.stembolt.com
Environment=LANG=en_US.UTF-8
SyslogIdentifier=battle_snake

[Install]
WantedBy=multi-user.target
```

Add a basic config for nginx to server traffic for the app

```sh
sudo touch /etc/nginx/sites-available/battle_snake
sudo ln -s /etc/nginx/sites-available /etc/nginx/sites-enabled/battle_snake
sudo vi /etc/nginx/sites-available/battle_snake
```

```config
upstream battle_snake {
    server 127.0.0.1:8080;
}
server{
    listen 80;
    server_name .battlesnake.stembolt.com;

    location / {
        try_files $uri @proxy;
    }

    location @proxy {
        include proxy_params;
        proxy_redirect off;
        proxy_pass http://battle_snake;
    }
}
```

```sh
sudo systemctl start nginx.service
sudo systemctl enable nginx.service
sudo systemctl start battle_snake.service
sudo systemctl enable battle_snake.service
```

Recommended to add to the deploy users .profile if you're going to spend any time on the server.

```sh
PATH=$HOME/battle_snake/bin:$PATH
PATH=$HOME/battle_snake/erts-8.2/bin:$PATH
```

On first run connect to the running application through a remote console:

```
ssh battle_snake
sudo su deploy
cd ~/battle_snake
./bin/battle_snake remote_shell
```

And the run the following to set up the schema.

```elixir
:mnesia.change_table_copy_type(:schema, node(), :disc_copies)
BattleSnake.GameForm.create_table(disc_copies: [node()])
BattleSnake.World.create_table(disc_copies: [node()])
:mnesia.add_table_index(BattleSnake.World, :game_form_id)
```
