# Media Server

A complete media server setup using Docker Compose with automated downloading, organization, and streaming capabilities.

## Guides and Resources

- https://akitaonrails.com/2024/04/03/meu-netflix-pessoal-com-docker-compose
- https://www.reddit.com/r/pirataria/comments/18ch7bt/guia_do_streaming_dom%C3%A9stico_automatizado_sonarr/

## Services Included

- **qBittorrent** (Port 8080) - BitTorrent client for downloading content
- **Jackett** (Port 9117) - Indexer proxy/translation for torrent trackers
- **FlareSolverr** (Port 8191) - Cloudflare bypass proxy for Jackett
- **Radarr** (Port 7878) - Movie collection manager
- **Sonarr** (Port 8989) - TV show collection manager
- **Bazarr** (Port 6767) - Subtitle management for movies and TV shows
- **Plex** (Port 32400) - Media server for streaming your content

## Quick Start

### Prerequisites

- Docker
- Docker Compose
- At least 10GB of free disk space

### Installation

1. Clone this repository:
```bash
git clone https://github.com/leonelthiesen/media-server.git
cd media-server
```

2. (Optional) Create a `.env` file to customize settings:
```bash
cp .env.example .env
# Edit .env with your preferred values
```

3. Start all services:
```bash
docker-compose up -d
```

4. Access the services at:
   - qBittorrent: http://localhost:8080
     - Check the default username/password in the qBittorrent container logs and change it immediately after logging in
   - Jackett: http://localhost:9117
   - Radarr: http://localhost:7878
   - Sonarr: http://localhost:8989
   - Bazarr: http://localhost:6767
   - Plex: http://localhost:32400/web

## Configuration

### Environment Variables

The services use the following default environment variables (can be customized via `.env` file):
- `PUID=1000` - User ID for file permissions
- `PGID=1000` - Group ID for file permissions
- `TZ=America/Sao_Paulo` - Timezone (change to your local timezone, e.g., `America/New_York`)
- `PLEX_CONFIG_PATH=./config` - Base path for plex configuration, need to be a ssd for transcoding performance
- `CONFIG_PATH=./config` - Base path for configuration files
- `DOWNLOADS_PATH=./downloads` - Path for downloads
- `MOVIES_PATH=./media/movies` - Path for movie library
- `TV_PATH=./media/tv` - Path for TV show library
- `QBITTORRENT_WEBUI_PORT=8080` - qBittorrent web UI port

To customize these values, copy `.env.example` to `.env` and edit the values.

### Volume Mappings

The configuration creates the following directory structure:
```
./config/          - Configuration files for all services
./downloads/       - Download directory for qBittorrent
./media/movies/    - Movies library for Plex
./media/tv/        - TV shows library for Plex
```

These directories will be created automatically when you start the services.

## Setup Guide

### 1. Configure qBittorrent
1. Access qBittorrent at http://localhost:8080
2. Login with default credentials (check container logs for username/password)
3. Change the default password in Tools → Options → Web UI

### 2. Configure Jackett
1. Access Jackett at http://localhost:9117
2. Add your preferred indexers
3. Copy the API key for use in Radarr and Sonarr

### 3. Configure FlareSolverr
FlareSolverr runs automatically. In Jackett, configure it as:
- FlareSolverr API URL: http://flaresolverr:8191

### 4. Configure Radarr (Movies)
1. Access Radarr at http://localhost:7878
2. Settings → Download Clients → Add qBittorrent
   - Host: qbittorrent
   - Port: 8080
   - Username: admin
   - Password: (your qBittorrent password)
3. Settings → Indexers → Add Torznab (from Jackett)
   - Use the Jackett API URL and key

### 5. Configure Sonarr (TV Shows)
1. Access Sonarr at http://localhost:8989
2. Configure similarly to Radarr

### 6. Configure Bazarr (Subtitles)
1. Access Bazarr at http://localhost:6767
2. Settings → Radarr → Add server
   - Address: http://radarr:7878
   - API Key: (from Radarr)
3. Settings → Sonarr → Add server
   - Address: http://sonarr:8989
   - API Key: (from Sonarr)

### 7. (Optional) Dubbed content (PT-BR)
By default, Radarr/Sonarr download releases with the original audio (subtitles are handled by Bazarr). To download a dubbed version only when you want it, create a separate **"Dublado"** Quality Profile and select it per movie/series. The default profile stays untouched.

#### 7.1 Create the Custom Formats
In **both** Radarr and Sonarr: Settings → Custom Formats → **+**

**Dublado PT-BR** (leave every condition as *not Required*, so matching any one is enough):
- Condition **Language**: `Portuguese (Brazil)` (or `Portuguese`)
- Condition **Release Title** (regex):
  ```
  \b(dublado|dual[ ._-]?(audio|áudio)|nacional|pt[ ._-]?br|multi[ ._-]?audio)\b
  ```

**Dual Áudio** (optional, to prefer releases that contain both original and dubbed audio):
- Condition **Release Title** (regex):
  ```
  \b(dual[ ._-]?(audio|áudio)|multi)\b
  ```

#### 7.2 Create the "Dublado" Quality Profile
Settings → Profiles → clone your current profile and name it **Dublado**:
- **Language** (Radarr only): `Any` — so multi-language releases are not rejected
- Custom Format scores:
  - `Dublado PT-BR`: **1000**
  - `Dual Áudio`: **100**
- **Minimum Custom Format Score**: **1000** — only grabs dubbed releases
  - Set it to `0` instead if you just want to *prefer* dubbed and fall back to the original audio when no dubbed release exists
- **Upgrade Until Custom Format Score**: **1100**

#### 7.3 Usage
- When adding a movie/series, choose the **Dublado** profile only for the titles you want dubbed
- For titles already in the library: edit the title (or use the Mass Editor for several) and change the profile to **Dublado**, then run *Search* or *Interactive Search*

#### 7.4 Tips
- Brazilian indexers in Jackett/Prowlarr usually have more dubbed releases (use FlareSolverr for the ones behind Cloudflare)
- Test the regex in Radarr via Settings → Custom Formats → *Test* with a title like `Movie.2023.1080p.WEB-DL.DUAL.AUDIO.PT-BR`
- In *Interactive Search*, the score column shows whether a release matched the Custom Formats — useful to tune the regex
- In Plex, set the preferred audio language per user (Settings → Languages) or switch the audio track during playback

### 8. Configure Plex
1. Access Plex at http://localhost:32400/web
2. Sign in or create a Plex account
3. Add libraries:
   - Movies: /movies
   - TV Shows: /tv

### 9. Configure TV Plex App
1. Open the Plex app on your TV
2. Sign in with your Plex account
3. Config the IP address of your Plex server (http://<your-server-ip>:32400)
4. If you have issues with the TV app not connecting, make sure to check your firewall settings and ensure that port 32400 is open.
4. If you keep having issues, force unsafe connections in the Plex app settings.

## Management

### Stop all services:
```bash
docker-compose down
```

### Update all services:
```bash
docker-compose pull
docker-compose up -d
```

### View logs:
```bash
docker-compose logs -f
```

### Restart a specific service:
```bash
docker-compose restart <service-name>
```

## License

This configuration is provided as-is for personal use.