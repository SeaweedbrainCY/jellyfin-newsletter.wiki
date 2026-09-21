> [!important]
> Jellyfin-Newsletter docs has been moved to [jellyfin-newsletter.seaweedbrain.xyz](https://jellyfin-newsletter.seaweedbrain.xyz/)

**The following is deprecated**



Jellyfin-Newsletter has built-in several troubleshooting tools to help you identify issues with your setup or help you contribute to the project 


# Debug mode 
You can enable the debug mode by seeting 
```yaml
debug: true
```
in your `config.yaml` file.

This will enable more verbose logging and display additional information provided by the script. It will not alter the behavior of the script, but it will help you understand what is happening under the hood.

# Dry-mode and dry-run options

You can enable the dry-run mode by setting 
```yaml
dry-run:
    enabled: true
```
in your config.yaml file. This will simulate the sending of emails without actually sending them. By default it will save in `/app/previews/` (for docker installation and `./previews/` for local installation) : 
- The generated HTML email under `newsletter_{date}_{time}.html`
- Add metadata in the HTML file about the configuration and infirmation about the newsletter generation.
- A json-metadata file alongside the HTML file with all the information about the newsletter generation.
- It will NOT send any email or test the SMTP connection.

You might need to **mount the `/app/previews/` folder** if you are using docker to access the generated files.

You can customize the dry-run settings directly in the `config.yaml` file :
```yaml
# Dry run settings
dry-run:
    # Enable dry-run mode instead of sending emails
    enabled: false

    # Test SMTP connection during dry-run mode
    # true = dry-run: test SMTP connection but don't send
    # false = preview-only: skip SMTP entirely
    test_smtp_connection: false

    # Directory to save preview files
    output_directory: "/app/config/previews/"

    # Preview filename pattern (supports {date}, {timestamp}, {time} placeholders)
    output_filename: "newsletter_{date}.html"

    # Include generation metadata in HTML comments
    include_metadata: true

    # Save email data as JSON file alongside HTML
    save_email_data: true
```