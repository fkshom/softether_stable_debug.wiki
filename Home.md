```sh
#!/usr/bin/env bash
# vpnserver.sh

cmd_view(){
  sudo less /usr/vpnserver/vpn_server.config
}

cmd_edit(){
  sudo /usr/vpnserver/vpnserver stop
  sudo vim /usr/vpnserver/vpn_server.config
}

cmd_stop(){
  sudo /usr/vpnserver/vpnserver stop
}

cmd_start(){
  sudo /usr/vpnserver/vpnserver start
}

cmd_restart(){
  cmd_stop
  cmd_start
}

cmd_status(){
  sudo /usr/vpncmd/vpncmd localhost:5555 /server /hub:default /password:softetherhub /cmd sessionlist
}
  
run(){
  subcommand="$1"
  shift
  if [ -z "$subcommand" ]; then
    subcommand="restart"
  fi
  if type "cmd_$subcommand" > /dev/null 2>&1; then
    "cmd_$subcommand" "$@"
  else
    #echo no subcommand
    cmd_status
  fi
}

run "$@"
```

```sh
#!/usr/bin/env bash
# vpnclient.sh

cmd_view(){
  sudo less /usr/vpnclient/vpn_client.config
}
cmd_edit(){
  sudo /usr/vpnclient/vpnclient stop
  sudo vim /usr/vpnclient/vpn_client.config
}

cmd_stop(){
  sudo /usr/vpnclient/vpnclient stop
}

cmd_start(){
  sudo /usr/vpnclient/vpnclient start
}

cmd_restart(){
  cmd_stop
  cmd_start
}

cmd_status(){
  sudo /usr/vpncmd/vpncmd localhost /client /cmd accountstatusget vpn0
}

run(){
  subcommand="$1"
  shift
  if [ -z "$subcommand" ]; then
    subcommand="restart"
  fi
  if type "cmd_$subcommand" > /dev/null 2>&1; then
    "cmd_$subcommand" "$@"
  else
    #echo no subcommand
    cmd_status
  fi
}

run "$@"
```