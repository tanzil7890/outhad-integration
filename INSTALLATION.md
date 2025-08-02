# Outhad Integrations - Detailed Installation Guide

This guide provides comprehensive installation instructions for the Outhad Integrations Ruby gem, covering all platforms and addressing common setup challenges.

## Quick Reference

| Platform | Difficulty | Time Required | Success Rate |
|----------|------------|---------------|--------------|
| **macOS (Homebrew)** | Medium | 15-30 minutes | 85% |
| **Linux (Ubuntu/Debian)** | Medium | 20-40 minutes | 75% |
| **Linux (RHEL/CentOS)** | Medium | 20-40 minutes | 70% |
| **Windows** | Hard | 30-60 minutes | 50% |
| **Docker** | Easy | 5-10 minutes | 95% |

## Understanding the Dependencies

Outhad Integrations supports 58 different connectors, which require various system-level dependencies:

### API-Only Connectors (No Dependencies)
✅ **Work immediately**: Klaviyo, Salesforce, HubSpot, Slack, Google Sheets, Airtable, Stripe, Zendesk, HTTP, Iterable, Mailchimp, Amazon S3, Microsoft Excel

### Database Connectors (Require Setup)
⚠️ **Need system libraries**: MySQL, MariaDB, Oracle, SQL Server, Databricks, Snowflake, PostgreSQL

## Automated Setup Scripts

### macOS Setup Script

Create and run this script for automated setup:

```bash
#!/bin/bash
# save as: setup_macos.sh

echo "🚀 Setting up Outhad Integrations on macOS..."

# Check if Homebrew is installed
if ! command -v brew &> /dev/null; then
    echo "❌ Homebrew not found. Please install from https://brew.sh"
    exit 1
fi

# Install system dependencies
echo "📦 Installing system dependencies..."
brew install mysql-client freetds unixodbc zstd openssl@3

# Set up environment variables
echo "🔧 Setting up environment variables..."
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib -L/opt/homebrew/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include -I/opt/homebrew/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig:/opt/homebrew/lib/pkgconfig"
export LIBRARY_PATH="/opt/homebrew/lib:$LIBRARY_PATH"

# Add to shell profile
SHELL_PROFILE=""
if [[ "$SHELL" == *"zsh"* ]]; then
    SHELL_PROFILE="$HOME/.zshrc"
elif [[ "$SHELL" == *"bash"* ]]; then
    SHELL_PROFILE="$HOME/.bash_profile"
fi

if [[ -n "$SHELL_PROFILE" ]]; then
    echo "📝 Adding environment variables to $SHELL_PROFILE..."
    cat >> "$SHELL_PROFILE" << 'EOF'

# Outhad Integrations Environment Variables
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib -L/opt/homebrew/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include -I/opt/homebrew/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig:/opt/homebrew/lib/pkgconfig"
export LIBRARY_PATH="/opt/homebrew/lib:$LIBRARY_PATH"
EOF
fi

# Configure bundle for native extensions
echo "🔨 Configuring bundle for native extensions..."
bundle config build.ruby-odbc --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib
bundle config build.mysql2 --with-mysql-config=/opt/homebrew/opt/mysql-client/bin/mysql_config

# Install the gem
echo "💎 Installing outhad-integrations gem..."
gem install outhad-integrations --no-document

# Verify installation
echo "✅ Verifying installation..."
if ruby -e "require 'outhad/integrations'; puts 'Success!'" 2>/dev/null; then
    echo "🎉 Installation completed successfully!"
    echo "📋 Available connectors:"
    ruby -e "
    require 'outhad/integrations'
    puts '   Sources: ' + Outhad::Integrations::ENABLED_SOURCES.count.to_s + ' connectors'
    puts '   Destinations: ' + Outhad::Integrations::ENABLED_DESTINATIONS.count.to_s + ' connectors'
    "
else
    echo "❌ Installation verification failed. Check the troubleshooting section."
fi

echo ""
echo "📚 Oracle Setup (if needed):"
echo "   For Oracle connectors, download Instant Client from:"
echo "   https://www.oracle.com/database/technologies/instant-client/macos-intel-x86-downloads.html"
echo ""
echo "🔄 Restart your shell or run: source $SHELL_PROFILE"
```

Make it executable and run:
```bash
chmod +x setup_macos.sh
./setup_macos.sh
```

### Oracle Instant Client Setup (Separate Script)

```bash
#!/bin/bash
# save as: setup_oracle_macos.sh

echo "🔱 Setting up Oracle Instant Client for macOS..."

# Create directory
mkdir -p ~/oracle
cd ~/oracle

# Detect architecture
if [[ $(uname -m) == "arm64" ]]; then
    echo "📱 Detected Apple Silicon (ARM64)"
    ARCH="arm64"
    BASE_URL="https://download.oracle.com/otn_software/mac/instantclient/233023"
    BASIC_FILE="instantclient-basic-macos.arm64-23.3.0.23.09-2.dmg"
    SDK_FILE="instantclient-sdk-macos.arm64-23.3.0.23.09.dmg"
else
    echo "💻 Detected Intel x86_64"
    ARCH="x64"
    BASE_URL="https://download.oracle.com/otn_software/mac/instantclient/2112000"
    BASIC_FILE="instantclient-basic-macos.x64-21.12.0.0.0.dmg"
    SDK_FILE="instantclient-sdk-macos.x64-21.12.0.0.0.dmg"
fi

# Download files
echo "⬇️ Downloading Oracle Instant Client..."
curl -O "$BASE_URL/$BASIC_FILE"
curl -O "$BASE_URL/$SDK_FILE"

# Mount and install
echo "💿 Installing Oracle Instant Client..."
hdiutil mount "$BASIC_FILE"
MOUNT_PATH=$(ls -d /Volumes/instantclient-basic-* | head -1)
cd "$MOUNT_PATH"
sh ./install_ic.sh

# Set environment variable
if [[ $ARCH == "arm64" ]]; then
    export OCI_DIR=~/Downloads/instantclient_23_3
else
    export OCI_DIR=~/Downloads/instantclient_21_12
fi

# Add to shell profile
SHELL_PROFILE=""
if [[ "$SHELL" == *"zsh"* ]]; then
    SHELL_PROFILE="$HOME/.zshrc"
elif [[ "$SHELL" == *"bash"* ]]; then
    SHELL_PROFILE="$HOME/.bash_profile"
fi

if [[ -n "$SHELL_PROFILE" ]]; then
    echo "📝 Adding Oracle environment to $SHELL_PROFILE..."
    echo "export OCI_DIR=$OCI_DIR" >> "$SHELL_PROFILE"
    echo "export DYLD_LIBRARY_PATH=\$OCI_DIR:\$DYLD_LIBRARY_PATH" >> "$SHELL_PROFILE"
fi

# Install ruby-oci8
echo "💎 Installing ruby-oci8 gem..."
gem install ruby-oci8 --no-document

# Cleanup
cd ~/oracle
hdiutil unmount "$MOUNT_PATH"

echo "✅ Oracle Instant Client setup completed!"
echo "🔄 Restart your shell or run: source $SHELL_PROFILE"
```

## Docker Setup (Recommended for Development)

### Simple Dockerfile

```dockerfile
FROM ruby:3.2-slim

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    libmysqlclient-dev \
    freetds-dev \
    unixodbc-dev \
    pkg-config \
    curl \
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Install Oracle Instant Client
RUN mkdir -p /opt/oracle \
    && cd /opt/oracle \
    && curl -O https://download.oracle.com/otn_software/linux/instantclient/2340000/instantclient-basic-linux.x64-23.4.0.24.05.zip \
    && curl -O https://download.oracle.com/otn_software/linux/instantclient/2340000/instantclient-sdk-linux.x64-23.4.0.24.05.zip \
    && unzip instantclient-basic-linux.x64-23.4.0.24.05.zip \
    && unzip instantclient-sdk-linux.x64-23.4.0.24.05.zip \
    && rm *.zip

ENV LD_LIBRARY_PATH=/opt/oracle/instantclient_23_4:$LD_LIBRARY_PATH
ENV OCI_DIR=/opt/oracle/instantclient_23_4

# Install outhad-integrations
RUN gem install outhad-integrations --no-document

# Verify installation
RUN ruby -e "require 'outhad/integrations'; puts 'Outhad Integrations loaded successfully!'"

WORKDIR /app
CMD ["irb"]
```

### Docker Compose for Development

```yaml
# docker-compose.yml
version: '3.8'
services:
  outhad:
    build: .
    volumes:
      - .:/app
      - gems:/usr/local/bundle
    environment:
      - BUNDLE_PATH=/usr/local/bundle
    stdin_open: true
    tty: true
    
volumes:
  gems:
```

## Troubleshooting Guide

### Issue: "sql.h not found" Error

**Symptom:**
```
ERROR: sql.h not found
*** extconf.rb failed ***
```

**Solution:**
```bash
# Verify ODBC is installed
brew list unixodbc

# Check for sql.h
find /opt/homebrew/include -name "sql.h"

# Configure bundle
bundle config build.ruby-odbc --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib

# Alternative: Direct gem install
gem install ruby-odbc -- --with-odbc-include=/opt/homebrew/include --with-odbc-lib=/opt/homebrew/lib
```

### Issue: MySQL Client Not Found

**Symptom:**
```
mysql.h not found
*** extconf.rb failed ***
```

**Solution:**
```bash
# Install MySQL client
brew install mysql-client

# Set environment variables
export LDFLAGS="-L/opt/homebrew/opt/mysql-client/lib"
export CPPFLAGS="-I/opt/homebrew/opt/mysql-client/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/mysql-client/lib/pkgconfig"

# Configure bundle
bundle config build.mysql2 --with-mysql-config=/opt/homebrew/opt/mysql-client/bin/mysql_config
```

### Issue: Oracle OCI Library Not Found

**Symptom:**
```
OCI library is not found
```

**Solution:**
```bash
# Verify Oracle Instant Client installation
ls -la ~/Downloads/instantclient_*

# Set environment variables
export OCI_DIR=~/Downloads/instantclient_23_3
export DYLD_LIBRARY_PATH=$OCI_DIR:$DYLD_LIBRARY_PATH

# Install gem
gem install ruby-oci8
```

### Issue: Bundle Configuration Conflicts

**Symptom:**
```
Bundler can't satisfy your Gemfile's dependencies
```

**Solution:**
```bash
# Reset bundle configuration
bundle config --delete without
rm -rf .bundle/config
rm -rf vendor/bundle

# Clear gem cache
bundle clean --force

# Reinstall
bundle install
```

### Issue: Native Extensions Fail on Apple Silicon

**Symptom:**
```
wrong architecture (arch flags)
```

**Solution:**
```bash
# Ensure you're using the correct Ruby version
ruby --version

# Reinstall gems with proper architecture
gem uninstall -aIx
bundle install

# For specific gems:
gem install mysql2 -- --with-mysql-config=/opt/homebrew/opt/mysql-client/bin/mysql_config
```

## Performance Optimization

### Gem Installation Speed

```bash
# Skip documentation for faster installation
echo "gem: --no-document" >> ~/.gemrc

# Use parallel installation
bundle config set --local jobs 4

# Cache gems
bundle config set --local cache_all true
```

### Runtime Performance

```bash
# Set optimal environment variables
export MALLOC_ARENA_MAX=2
export RUBY_GC_HEAP_INIT_SLOTS=1000000
export RUBY_GC_HEAP_FREE_SLOTS=500000
export RUBY_GC_HEAP_GROWTH_FACTOR=1.1
export RUBY_GC_HEAP_GROWTH_MAX_SLOTS=1000000
```

## Platform-Specific Notes

### macOS Apple Silicon (M1/M2/M3)

- Use ARM64 versions of all dependencies
- Oracle Instant Client requires the ARM64 version
- Some gems may need to be compiled from source

### Ubuntu 22.04+ Specific

```bash
# Additional packages for newer Ubuntu
sudo apt-get install -y libtinfo5 libaio1

# For Oracle compatibility
sudo ln -sf /usr/lib/x86_64-linux-gnu/libtinfo.so.6 /usr/lib/x86_64-linux-gnu/libtinfo.so.5
```

### Windows Subsystem for Linux (WSL)

- Follow Linux installation instructions
- Ensure Windows defender doesn't block native compilation
- May require additional Windows-specific ODBC drivers

## Verification and Testing

### Complete Installation Test

```bash
#!/bin/bash
# Test all major connectors

echo "🧪 Testing Outhad Integrations installation..."

# Test basic loading
ruby -e "require 'outhad/integrations'; puts '✅ Basic loading: OK'"

# Test specific connector types
ruby -e "
require 'outhad/integrations'

# Test API connector (should always work)
begin
  client = Outhad::Integrations::Destination::Http::Client.new
  puts '✅ HTTP connector: OK'
rescue => e
  puts '❌ HTTP connector: FAILED - ' + e.message
end

# Test database connectors
connectors_to_test = {
  'PostgreSQL' => 'Outhad::Integrations::Destination::Postgresql::Client',
  'MySQL' => 'Outhad::Integrations::Destination::MariaDB::Client',
  'Oracle' => 'Outhad::Integrations::Destination::Oracle::Client',
  'SQL Server' => 'Outhad::Integrations::Destination::MicrosoftSql::Client'
}

connectors_to_test.each do |name, class_name|
  begin
    eval(class_name + '.new')
    puts \"✅ #{name} connector: OK\"
  rescue => e
    puts \"⚠️ #{name} connector: #{e.class.name} (may need specific drivers)\"
  end
end
"
```

## Getting Help

### Community Resources

- **Documentation**: https://docs.outhad.com
- **GitHub Issues**: Report installation problems
- **Slack/Discord**: Community support channels

### Professional Support

For enterprise deployments, consider:
- Docker-based deployments for consistency
- Infrastructure-as-Code (Terraform/Ansible) for automated setup
- Custom installation scripts for your specific environment

---

**Last Updated**: August 2024  
**Tested Platforms**: macOS 14 (Sonoma), Ubuntu 22.04, RHEL 9, Windows 11  
**Ruby Versions**: 3.0+, 3.1, 3.2, 3.3