<h1 align="center" style="padding-top: 60px;padding-bottom: 40px;">
    <a href="https://electerm.org">
        <img src="https://github.com/electerm/electerm-resource/raw/master/static/images/electerm.png", alt="" />
    </a>
</h1>

[English](README.md) | [中文](README_CN.md)

# Java Electerm Sync Server

[![Build Status](https://github.com/electerm/electerm-sync-server-java/actions/workflows/linux.yml/badge.svg)](https://github.com/electerm/electerm-sync-server-java/actions)


A simple, lightweight data synchronization server for [Electerm](https://github.com/electerm/electerm), built with Java and Spark. It provides a REST API for syncing bookmarks, history, and other data across Electerm instances.

## Prerequisites

- **Java 17**: Required for building and running the server. Download from [Adoptium](https://adoptium.net/) or your preferred JDK provider.
- **Gradle**: Included via the Gradle Wrapper (`gradlew`), so no separate installation needed.
- **Git**: For cloning the repository.

## Installation

1. **Clone the repository**:

   ```bash
   git clone https://github.com/electerm/electerm-sync-server-java.git
   cd electerm-sync-server-java
   ```

2. **Set up the environment file**:

   ```bash
   cp sample.env .env
   ```

   Edit `.env` with your preferred settings (see Configuration below).

## Configuration

The server uses environment variables from a `.env` file for configuration. Key settings include:

- `JWT_SECRET`: A secret key for JWT token signing (generate a strong random string).
- `JWT_USER_NAME`: Username for authentication.
- `JWT_USER_PASSWORD`: Password for authentication.
- `PORT`: Server port (default: 7837).
- `DB_URL`: H2 database URL (default: embedded database).

Example `.env`:

```properties
JWT_SECRET=your-super-secret-key-here
JWT_USER_NAME=admin
JWT_USER_PASSWORD=securepassword
PORT=7837
DB_URL=jdbc:h2:./electerm_sync_db
```

**Security Note**: Never commit `.env` to version control. Use strong, unique values for secrets.

## Running the Server

### Development Mode
For quick testing or development:
```bash
./gradlew run
```
- Starts the server on `http://127.0.0.1:7837`.
- Output will show: `server running at http://127.0.0.1:7837`.
- Press `Ctrl+C` to stop.

### Production Mode
1. **Build the application**:
   ```bash
   ./gradlew build
   ```

2. **Extract the distribution**:
   ```bash
   tar -xvf build/distributions/electerm-sync-server-java.tar
   cd electerm-sync-server-java
   ```

3. **Run the server**:
   ```bash
   ./bin/electerm-sync-server-java
   ```
   - Runs in the foreground. Use `&` to background it: `./bin/electerm-sync-server-java &`.
   - Access at `http://127.0.0.1:7837` (or your configured port).

## Using with Electerm

1. In Electerm, go to **Settings > Sync**.
2. Select **Custom Sync Server**.
3. Set:
   - **Server URL**: `http://127.0.0.1:7837` (or your server's URL).
   - **JWT Secret**: The `JWT_SECRET` from your `.env`.
   - **Username**: The `JWT_USER_NAME` from your `.env`.
4. Save and sync your data.

The API endpoint is `http://127.0.0.1:7837/api/sync`.

## Testing

Run the test suite:
```bash
./gradlew test
```
- Uses JUnit for unit tests.
- Reports are in `build/reports/tests/test/index.html`.

## Customization

### Writing Your Own Data Store

The server uses an H2 database by default, but you can implement custom storage.

1. Implement the data store interface by extending or referencing `DataStore.java`.
2. Update `App.java` to use your custom store.
3. Rebuild and run.

Example: Take [src/main/java/ElectermSync/DataStore.java](src/main/java/ElectermSync/DataStore.java) as a reference for read/write methods.

## Docker

For containerized deployment, see [electerm-sync-server-java-docker](https://github.com/Aliang-code/electerm-sync-server-java-docker).

## Sync Servers in Other Languages

Explore alternatives: [Custom Sync Server Wiki](https://github.com/electerm/electerm/wiki/Custom-sync-server).

## About electerm

electerm is an open-source terminal that supports SSH, SFTP, Telnet, serial connections, RDP, VNC, Spice, and FTP (Linux, Mac, Windows, Android, HarmonyOS, iOS).

<p>
  <a href="https://electerm.org/#windows"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/windows.svg" width="104" alt="Download for Windows"></a>
  <a href="https://electerm.org/#mac"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/mac.svg" width="104" alt="Download for macOS"></a>
  <a href="https://electerm.org/#linux"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/linux.svg" width="104" alt="Download for Linux"></a>
  <a href="https://electerm.org/#android"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/android.svg" width="104" alt="Download for Android"></a>
  <a href="https://electerm.org/#harmony"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/harmony.svg" width="104" alt="Download for HarmonyOS"></a>
  <a href="https://electerm.org/#ios"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/ios.svg" width="104" alt="Download for iOS"></a>
</p>

<p>
  <a href="https://electerm.org/#windows-win7">Windows&nbsp;7</a>&nbsp;·&nbsp;<a href="https://electerm.org/#mac">macOS&nbsp;10.15+</a>
  &emsp;
  <a href="https://electerm.org/#linux-x86_64_legacy">Ubuntu&nbsp;18.04</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-x86_64_legacy">UOS</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-x86_64_legacy">Kylin</a>
  &emsp;
  <a href="https://electerm.org/#linux-loong64">LoongArch</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-riscv64">RISC&#8209;V</a>&nbsp;·&nbsp;<a href="https://electerm.org/#linux-ppc64le">PowerPC</a>
</p>

<p>
  <a href="https://electerm.org">Home</a> ·
  <a href="https://docs.electerm.org">Docs</a> ·
  <a href="https://theme.electerm.org">Theme</a> ·
  <a href="https://github.com/electerm/electerm-web-docker">Docker</a> ·
  <a href="https://demo.electerm.org">Demo</a> ·
  <a href="https://www.microsoft.com/store/apps/9NCN7272GTFF">Microsoft&nbsp;Store</a> ·
  <a href="https://apps.apple.com/us/app/electerm/id6792971552">App&nbsp;Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=org.electerm.electerm">Google&nbsp;Play</a> ·
  <a href="https://appgallery.huawei.com/app/detail?id=org.electerm.electerm">AppGallery</a> ·
  <a href="https://snapcraft.io/electerm">Snap&nbsp;Store</a>
  <br>
  <a href="https://repos.electerm.org/deb">deb&nbsp;repo</a> ·
  <a href="https://repos.electerm.org/rpm">rpm&nbsp;repo</a> ·
  <a href="https://github.com/electerm/electerm-android">Android</a> ·
  <a href="https://github.com/electerm/electerm-harmony">HarmonyOS</a>
</p>

<div>🌐 <strong><a href="https://cloud.electerm.org">electerm online</a></strong> — Public free online electerm app</div>
<div>🤖 <strong><a href="https://ai.electerm.org">electerm AI</a></strong> — Free AI for electerm users</div>
<div>💻 <strong><a href="https://github.com/electerm/electerm-web">electerm-web</a></strong> — Web app version running in browser (including mobile device)</div>

## License

MIT
