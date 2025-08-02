
## Outhad Integrations

Outhad integrations is the collection of connectors built on top of [Outhad protocol](https://docs.outhad.com/guides/architecture/outhad-protocol).

Outhad protocol is an open source standard for moving data between data sources to any third-part destinations.
Anyone can build a connetor with basic ruby knowledge using the protocol.

## Installation

### Quick Start (API Connectors Only)

For HTTP-based connectors (Klaviyo, Salesforce, HubSpot, Slack, etc.), you can install directly:

```bash
gem install outhad-integrations
```

### Full Installation (All Database Connectors)

For complete functionality including database connectors, follow the platform-specific setup below.

## Platform-Specific Setup

### macOS (Recommended)

#### Step 1: Install System Dependencies

```bash
# Install required system libraries
brew install mysql-client freetds unixodbc zstd openssl@3

# Configure environment variables
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig"
```

#### Step 2: Install Oracle Instant Client (for Oracle connectors)

```bash
# Download Oracle Instant Client (ARM64 for Apple Silicon)
mkdir -p ~/oracle
cd ~/oracle

# Download basic and SDK packages from Oracle
curl -O https://download.oracle.com/otn_software/mac/instantclient/233023/instantclient-basic-macos.arm64-23.3.0.23.09-2.dmg
curl -O https://download.oracle.com/otn_software/mac/instantclient/233023/instantclient-sdk-macos.arm64-23.3.0.23.09.dmg

# Mount and install
hdiutil mount instantclient-basic-macos.arm64-23.3.0.23.09-2.dmg
cd "/Volumes/instantclient-basic-macos.arm64-23.3.0.23.09-2"
sh ./install_ic.sh

# Set environment variable
export OCI_DIR=~/Downloads/instantclient_23_3
```

#### Step 3: Configure Bundle for Native Extensions

```bash
# Configure build options for native gems
bundle config build.ruby-odbc --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib
bundle config build.mysql2 --with-mysql-config=/opt/homebrew/opt/mysql-client/bin/mysql_config
```

#### Step 4: Install the Gem

```bash
# Install with environment variables set
export OCI_DIR=~/Downloads/instantclient_23_3
export LIBRARY_PATH="/opt/homebrew/lib:$LIBRARY_PATH"
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib -L/opt/homebrew/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include -I/opt/homebrew/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig:/opt/homebrew/lib/pkgconfig"

gem install outhad-integrations
# or
bundle add outhad-integrations
```

### Linux (Ubuntu/Debian)

```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install -y \
  libmysqlclient-dev \
  freetds-dev \
  unixodbc-dev \
  build-essential \
  pkg-config

# Install Oracle Instant Client
wget https://download.oracle.com/otn_software/linux/instantclient/2340000/instantclient-basic-linux.x64-23.4.0.24.05.zip
wget https://download.oracle.com/otn_software/linux/instantclient/2340000/instantclient-sdk-linux.x64-23.4.0.24.05.zip

unzip instantclient-basic-linux.x64-23.4.0.24.05.zip
unzip instantclient-sdk-linux.x64-23.4.0.24.05.zip

export LD_LIBRARY_PATH=/opt/oracle/instantclient_23_4:$LD_LIBRARY_PATH
export OCI_DIR=/opt/oracle/instantclient_23_4

# Install gem
gem install outhad-integrations
```

### Linux (RHEL/CentOS/Fedora)

```bash
# Install system dependencies
sudo yum install -y \
  mysql-devel \
  freetds-devel \
  unixODBC-devel \
  gcc \
  gcc-c++ \
  make \
  pkg-config

# Follow Oracle Instant Client setup from Ubuntu section
# Install gem
gem install outhad-integrations
```

### Windows

1. **Install Ruby DevKit** for native extension compilation
2. **Download and install database drivers:**
   - MySQL Connector/C
   - Oracle Instant Client
   - Microsoft ODBC Driver for SQL Server
3. **Set environment variables** pointing to driver locations
4. **Install gem:**
   ```cmd
   gem install outhad-integrations
   ```

## Connector Dependencies

Different connectors require different system dependencies:

| **Connector Type** | **Required Dependencies** | **macOS Install** |
|-------------------|---------------------------|-------------------|
| **MySQL/MariaDB** | mysql-client, mysql2 gem | `brew install mysql-client` |
| **Oracle** | Oracle Instant Client, ruby-oci8 | Manual download + install |
| **SQL Server** | FreeTDS, tiny_tds gem | `brew install freetds` |
| **Databricks/Snowflake** | ODBC drivers, ruby-odbc | `brew install unixodbc` |
| **PostgreSQL** | pg gem (usually works) | Built-in |
| **API Connectors** | None (HTTP only) | ✅ Ready |

## Troubleshooting

### Common Issues

#### 1. "sql.h not found" (ruby-odbc)
```bash
# Solution: Configure ODBC paths
bundle config build.ruby-odbc --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib

# Or for direct gem install:
gem install ruby-odbc -- --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib
```

#### 2. "mysql.h not found" (mysql2)
```bash
# Solution: Configure MySQL paths
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig"
```

#### 3. "OCI library not found" (ruby-oci8)
```bash
# Solution: Set Oracle environment
export OCI_DIR=~/Downloads/instantclient_23_3
export DYLD_LIBRARY_PATH=$OCI_DIR:$DYLD_LIBRARY_PATH
```

#### 4. Bundle configuration conflicts
```bash
# Reset bundle config
bundle config --delete without
rm -rf .bundle/config
bundle install
```

### Verify Installation

```bash
# Test basic functionality
ruby -e "require 'outhad/integrations'; puts 'Success: Outhad Integrations loaded!'"

# Test specific connectors
ruby -e "
require 'outhad/integrations'
puts 'Available connectors:'
puts 'Sources: ' + Outhad::Integrations::ENABLED_SOURCES.join(', ')
puts 'Destinations: ' + Outhad::Integrations::ENABLED_DESTINATIONS.join(', ')
"
```

## Docker Alternative

For easier setup, consider using Docker:

```dockerfile
FROM ruby:3.2

# Install system dependencies
RUN apt-get update && apt-get install -y \
  libmysqlclient-dev \
  freetds-dev \
  unixodbc-dev \
  && rm -rf /var/lib/apt/lists/*

# Install gem
RUN gem install outhad-integrations

CMD ["ruby"]
```


### Usage

#### Source
```
source = Outhad::Integrations::Source::[CONNECTOR_NAME]::Client.new
source.read(sync_config)
```
#### Destination

```
destination = Outhad::Integrations::Destination::[CONNECTOR_NAME]::Client.new
destination.write(sync_config, records)
```

#### Supported methods 
Please refer [Outhad Protocol](https://docs.outhad.com/guides/architecture/outhad-protocol) to understand more about the supported methods on source and destination

## Development

- **Install Dependencies**
  - Command: `bin/setup`
  - Description: After checking out the repo, run this command to install dependencies.

- **Run Tests**
  - Command: `rake spec`
  - Description: Run this command to execute the tests.

- **Interactive Prompt**
  - Command: `bin/console`
  - Description: For an interactive prompt that allows you to experiment, run this command.

- **Install Gem Locally**
  - Command: `bundle exec rake install`
  - Description: To install this gem onto your local machine, run this command.

- **Release New Version**
  - Steps:
    1. Update the version number in `rollout.rb`.
    2. Command: `bundle exec rake release`
    3. Description: This command will create a git tag for the version, push git commits and the created tag, and push the `.gem` file to [rubygems.org](https://rubygems.org).
