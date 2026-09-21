> [!important]
> Jellyfin-Newsletter docs has been moved to [jellyfin-newsletter.seaweedbrain.xyz](https://jellyfin-newsletter.seaweedbrain.xyz/)

**The following is deprecated**


Jellyfin-Newsletter comes with built-in and embedded themes (listed [here](https://github.com/SeaweedbrainCY/jellyfin-newsletter#custom-themes). However, before your new beautiful theme gets included in the official themes, you can just instruct Jellyfin-Newsletter to use a local theme file. 

## Run Jellyfin-Newsletter with a local theme file
### Docker compose
#### Instructions
In order to use local theme file, you must 
1. Create the HTML theme file following the [theme creation guide](engine-go/internal/template/themes/README.md). 
2. Store it in a directory (for example `my_themes`) and name the HTML file after your theme name (for example `dracula.html` for `dracula` theme)
3. Mount the directory into the docker container (for example mount `my_themes` at `/app/my_themes`)
4. Modify the entrypoint to call jellyfin-newsletter with the `-themes-dir` arg to points (for example `entrypoint: /app/entrypoint -config /app/config/config.yml -themes-dir /app/my_themes`)
5. Edit your `config.yml` to reference your theme name (for example: `theme: "dracula"`)

#### Full example
`~/jellyfin-newsletter/my_themes/dracula.html`:
```html
<!doctype html>
<html lang="{{.HTMLLang}}" dir="{{.HTMLDir}}">
    <head>
    </head>
    <body>
         Your super theme
    </body>
</html>
``` 

`~/jellyfin-newsletter/config/config.yml`:
```yaml
[...] 

email_template:
  theme: "dracula" # <-- HERE
  language: "en"
  subject: ""
  title: ""
  subtitle: ""
  jellyfin_url: ""
  unsubscribe_email: ""
  jellyfin_owner_name: ""


 [...] 
```
`~/jellyfin-newsletter/docker-compose.yml`:
```yaml
services:
  jellyfin-newsletter:
    container_name: jellyfin-newsletter
    image: "ghcr.io/seaweedbraincy/jellyfin-newsletter:1.0.0"
    environment:
      USER_UID: 1000
      USER_GID: 1000
      TZ: "America/Toronto"
    volumes:
      - "./config:/app/config"
      - "./my_themes:/app/my_themes" # <-- HERE
    entrypoint: /app/entrypoint -config /app/config/config.yml -themes-dir /app/my_themes # <-- HERE
```

And you're good to go !

> [!note]
> **If your local theme directory doesn't have the theme mentioned in your config file, Jellyfin-Newsletter will try to find in the default embedded themes.**
>
> If the theme is still not found, the script will fail to start.