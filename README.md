# Nagios Cheat Sheet

## Installation
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nagios3 nagios-nrpe-plugin nagios-plugins-contrib

# CentOS/RHEL
sudo yum install epel-release
sudo yum install nagios nagios-plugins-all

# Service management
sudo systemctl start nagios
sudo systemctl enable nagios
sudo systemctl status nagios
```

## Configuration Files
```bash
# Main configuration
/etc/nagios/nagios.cfg          # Main config
/etc/nagios/objects/            # Object definitions
/etc/nagios/objects/hosts.cfg   # Host definitions
/etc/nagios/objects/services.cfg # Service definitions
/etc/nagios/objects/commands.cfg # Command definitions
/var/log/nagios/nagios.log      # Log file
```

## Host Configuration
```cfg
# /etc/nagios/objects/hosts.cfg
define host {
    use                     linux-server
    host_name               web-server-01
    alias                   Web Server 01
    address                 192.168.1.10
    max_check_attempts      5
    check_period            24x7
    notification_interval   30
    notification_period     24x7
    notification_options    d,u,r
    contact_groups          admins
}

define hostgroup {
    hostgroup_name  web-servers
    alias           Web Servers
    members         web-server-01,web-server-02
}
```

## Service Configuration
```cfg
# /etc/nagios/objects/services.cfg
define service {
    use                     generic-service
    host_name               web-server-01
    service_description     HTTP
    check_command           check_http
    max_check_attempts      4
    normal_check_interval   5
    retry_check_interval    1
    notification_interval   60
    notification_period     24x7
    notification_options    w,u,c,r
    contact_groups          admins
}

# Service template
define service {
    use                     generic-service
    hostgroup_name          web-servers
    service_description     SSH
    check_command           check_ssh
}
```

## Commands
```cfg
# /etc/nagios/objects/commands.cfg
define command {
    command_name    check_http_port
    command_line    /usr/lib/nagios/plugins/check_http -H $HOSTADDRESS$ -p $ARG1$
}

define command {
    command_name    check_mysql
    command_line    /usr/lib/nagios/plugins/check_mysql -H $HOSTADDRESS$ -u $ARG1$ -p $ARG2$
}

define command {
    command_name    notify-service-by-email
    command_line    /usr/bin/printf "%b" "Service: $SERVICEDESC$\nHost: $HOSTNAME$\nState: $SERVICESTATE$" | /bin/mail -s "Nagios Alert" $CONTACTEMAIL$
}
```

## Common Plugins
```bash
# Check HTTP
/usr/lib/nagios/plugins/check_http -H example.com
/usr/lib/nagios/plugins/check_http -H example.com -p 8080 -u /health

# Check SSH
/usr/lib/nagios/plugins/check_ssh -H 192.168.1.10

# Check disk space
/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /

# Check load
/usr/lib/nagios/plugins/check_load -w 15,10,5 -c 30,25,20

# Check processes
/usr/lib/nagios/plugins/check_procs -w 250 -c 400

# Custom plugin
/usr/lib/nagios/plugins/check_custom_app.sh
```

## NRPE Configuration
```cfg
# /etc/nagios/nrpe.cfg (on remote host)
allowed_hosts=127.0.0.1,192.168.1.5
command[check_users]=/usr/lib/nagios/plugins/check_users -w 5 -c 10
command[check_load]=/usr/lib/nagios/plugins/check_load -w 15,10,5 -c 30,25,20
command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/hda1

# On Nagios server
define command {
    command_name    check_nrpe
    command_line    /usr/lib/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
}
```

## Notifications
```cfg
# Contact definition
define contact {
    contact_name                    admin
    alias                           System Administrator
    service_notification_period    24x7
    host_notification_period       24x7
    service_notification_options   w,u,c,r
    host_notification_options      d,u,r
    service_notification_commands  notify-service-by-email
    host_notification_commands     notify-host-by-email
    email                          admin@company.com
}

define contactgroup {
    contactgroup_name   admins
    alias               Nagios Administrators
    members             admin,backup-admin
}
```

## Web Interface
```bash
# Access web interface
http://your-server/nagios/

# Default credentials (change immediately)
Username: nagiosadmin
Password: nagios

# Add web user
sudo htpasswd /etc/nagios/htpasswd.users newuser
```

## Troubleshooting
```bash
# Check configuration
sudo nagios -v /etc/nagios/nagios.cfg

# Reload configuration
sudo systemctl reload nagios

# Check logs
tail -f /var/log/nagios/nagios.log

# Debug plugin
sudo -u nagios /usr/lib/nagios/plugins/check_http -H example.com -v
```

## Official Links
- [Nagios Documentation](https://www.nagios.org/documentation/)
- [Plugin Development](https://nagios-plugins.org/doc/guidelines.html)
- [Configuration Guide](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/)