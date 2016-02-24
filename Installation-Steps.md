#### Core & Web on bare Debian 8
0. Install python3, python3-pip, python3-psycopg2, postgresql, postgresql-server-dev-X.Y, liblua5.1-0-dev, libffi-dev from repos
0. pip3 install virtualenv
0. Create virtualenv
0. Clone repo
0. Use pip to install common, web and core packages
0. Run setup scripts for all installed packages

#### Agent on XenServer
0. Enable CentOS repo
0. Install gcc, make, openssl, openssl-devel using yum
0. Add prophasis user
0. Build and install Python 3 from source (installed to prophasis user's home dir to keep away from rest of system)