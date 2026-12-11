
# Create groups
sudo groupadd m1readers
sudo groupadd m1operators

# Create users
sudo useradd -m -G m1readers m1reader
sudo useradd -m -G m1readers,m1operators m1operator
sudo useradd -m m1retired

# Create course directories
sudo mkdir -p /srv/courselab/working
sudo mkdir -p /srv/courselab/published

# Create test file
echo "Team notice" | sudo tee /srv/courselab/published/notice.txt

# Configure published directory permissions
sudo chown -R root:m1readers /srv/courselab/published
sudo chmod 2750 /srv/courselab/published
sudo chmod 640 /srv/courselab/published/notice.txt

# Configure working directory permissions
sudo chown root:m1operators /srv/courselab/working
sudo chmod 2770 /srv/courselab/working

# Disable retired account
sudo usermod -L -e 1 -s /sbin/nologin m1retired

# Verify configuration
ls -ld /srv/courselab/published /srv/courselab/working
id m1reader
id m1operator
