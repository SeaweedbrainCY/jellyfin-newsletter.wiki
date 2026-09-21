> [!important]
> Jellyfin-Newsletter docs has been moved to [jellyfin-newsletter.seaweedbrain.xyz](https://jellyfin-newsletter.seaweedbrain.xyz/)

**The following is deprecated**



**You may want to use dynamic values in your newsletter. That's what these placeholders are used for!**

For every custom strings you can modify in the configuration file (`config.yml`), you can insert placeholders that will be replaced in the final email. 
### Available placeholders 
Currently, the following placeholders are available : 
| Placeholder | Old Placeholder (`< v1.0.0`) | Example | Description | Version |
|---|---|---|---|---|
|`{{.Date}}` | `{date}` | `2025-06-19` | Date of the day. Format `Y-m-d`. | `>= v1.0.0` |
|`{{.DayName}}` | `{day_name}` | `Monday` | Today's day name, localized. | `>= v1.0.0` |
|`{{.DayNumber}}` | `{day_number}` | `19` | Today's day number of the month. | `>= v1.0.0` |
|`{{.MonthName}}` | `{month_name}` | `June` | Current month name, localized. | `>= v1.0.0` |
|`{{.MonthNumber}}` | `{month_number}` | `06` | Current month number. | `>= v1.0.0` |
|`{{.Year}}` | `{year}` | `2025` | Current year. | `>= v1.0.0` |
|`{{.StartDate}}` | `{start_date}` | `2025-05-18` | First date new additions are taken into account. Depends on `observed_period_days` config parameter. Format `Y-m-d`. | `>= v1.0.0` |
|`{{.StartDayName}}` | `{start_day_name}` | `Sunday` | Day name of the first observed date. | `>= v1.0.0` |
|`{{.StartDayNumber}}` | `{start_day_number}` | `19` | Day number of the first observed date. | `>= v1.0.0` |
|`{{.StartMonthName}}` | `{start_month_name}` | `May` | Month name of the first observed date. | `>= v1.0.0` |
|`{{.StartMonthNumber}}` | `{start_month_number}` | `05` | Month number of the first observed date. | `>= v1.0.0` |
|`{{.StartYear}}` | `{start_year}` | `2025` | Year of the first observed date. | `>= v1.0.0` |

> [!Note]
> Don't see what you are looking for? [Open an issue](https://github.com/SeaweedbrainCY/jellyfin-newsletter/issues) to request a new custom value!

> [!Warning]
> If you try using a placeholder that doesn't exist, the placeholder key `{{.ExamplePlaceholder}}` will not be replaced in the final email.

### Example 
Let's customize the email subject. 

In `config.yml` : 
```yml
[...]
email_template:
  language: "en"
  subject: "New addition of {{.MonthName}}"
[...]
```
Result : 

<img width="261" alt="Capture d’écran 2025-06-19 à 11 51 55" src="https://github.com/user-attachments/assets/33a8909d-fd00-4a6f-8292-89f3a7618da5" />

> [!Note]
> Change the `language` field to one of the supported language to get localized date name !

