#### Core & Web on bare Debian 8
0. Install python3, python3-pip, python3-psycopg2, postgresql, postgresql-server-dev-X.Y, liblua5.1-0-dev, libffi-dev from repos
0. pip3 install virtualenv
0. Create virtualenv
0. Clone repo
0. Use pip to install common, web and core packages
0. Run setup scripts for all installed packages
0. Daemonise processes (e.g. supervisord)

#### Agent on XenServer
0. Enable CentOS repo
0. Install gcc, make, openssl, openssl-devel, git using yum
0. Add prophasis user
0. Build and install Python 3 from source (installed to prophasis user's home dir to keep away from rest of system)
0. Use system-config-securitylevel-tui to allow port 4048 through the firewall and then restart iptables
0. Create virtualenv
0. Use pip to install agent package
0. Run agent setup script

#### Agent on FreeBSD
0. Install Python 3 and PIP from ports
0. Install virtualenv using pip
0. Create prophasis user and switch into it
0. Create and enter virtualenv
0. Use pip to install agent package
0. Run agent setup script