**Command**

Support 1.1.0～

| name | UI | Remark |
|:-----|:--:|--------|
|command|〇||
|pipe_match_json|✖|BaseRule.config|
|pipe_alert_text|✖|BaseRule.config|

---

**Email**

| name | UI | Remark |
|:-----|:--:|--------|
|email|〇||
|smtp_host|✖|BaseRule.config|
|smtp_ssl|✖|BaseRule.config|
|from_addr|〇||
|smtp_auth_file|✖|BaseRule.config|
|smtp_key_file|✖|BaseRule.config|
|smtp_cert_file|✖|BaseRule.config|
|cc|〇||
|bcc|〇||
|email_from_field|✖|BaseRule.config|
|email_add_domain|✖|BaseRule.config|
|email_format|✖|BaseRule.config|
|email_reply_to|〇||

---

**Jira**

| name | UI | Remark |
|:-----|:--:|--------|
|jira_server|✖|BaseRule.config|
|jira_account_file|✖|BaseRule.config|
|jira_project|〇||
|jira_issuetype|〇||
|jira_components|〇||
|jira_label|✖|BaseRule.config|
|jira_description|✖|BaseRule.config|
|jira_assignee|✖|BaseRule.config|
|jira_max_age|✖|BaseRule.config|
|jira_priority|✖|BaseRule.config|
|jira_bump_tickets|✖|BaseRule.config|
|jira_bump_not_in_statuses|✖|BaseRule.config|
|jira_bump_in_statuses|✖|BaseRule.config|
|jira_bump_after_inactivity|✖|BaseRule.config|
|jira_bump_only|✖|BaseRule.config|
|jira_transition_to|✖|BaseRule.config|
|jira_watchers|✖|BaseRule.config|
|custom field|✖|BaseRule.config|

---

**OpsGenie**

Not Support

---

**AWS SNS**

Support 1.2.0～

Item name is different from elastalert<br>

aws_profile → sns_aws_profile<br>
aws_access_key_id → sns_aws_access_key_id<br>
aws_secret_access_key → sns_aws_access_key_id<br>
aws_region → sns_aws_region<br>

| name | UI | Remark |
|:-----|:--:|--------|
|sns_topic_arn|〇||
|sns_aws_profile|〇||
|sns_aws_access_key_id|〇||
|sns_aws_secret_access_key|〇||
|sns_aws_region|〇||

---

**MS Teams**

Support 1.1.0～

| name | UI | Remark |
|:-----|:--:|--------|
|ms_teams_webhook_url|〇||
|ms_teams_proxy|✖|BaseRule.config|
|ms_teams_alert_summary|✖|'Alert'(Fixed value)|
|ms_teams_alert_fixed_width|✖|BaseRule.config|
|ms_teams_theme_color|〇||

---

**Slack**

| name | UI | Remark |
|:-----|:--:|--------|
|slack_webhook_url|✖|BaseRule.config|
|slack_proxy|✖|BaseRule.config|
|slack_username_override|〇||
|slack_channel_override|〇||
|slack_title_link|〇||
|slack_emoji_override|〇||
|slack_icon_url_override|✖|BaseRule.config|
|slack_msg_color|〇||
|slack_parse_override|✖|BaseRule.config|
|slack_text_string|✖|BaseRule.config|
|slack_alert_fields|✖|BaseRule.config|
|slack_ignore_ssl_errors|✖|BaseRule.config|
|slack_timeout|✖|BaseRule.config|
|slack_ca_certs|✖|BaseRule.config|
|slack_attach_kibana_discover_url|〇(1.6.0)||
|slack_kibana_discover_color|〇(1.6.0)||
|slack_kibana_discover_title|〇(1.6.0)||

---

**Mattermost**

Support 1.1.0～

| name | UI | Remark |
|:-----|:--:|--------|
|mattermost_webhook_url|✖|BaseRule.config|
|mattermost_proxy|✖|BaseRule.config|
|mattermost_ignore_ssl_errors|✖|BaseRule.config|
|mattermost_username_override|〇||
|mattermost_channel_override|〇||
|mattermost_icon_url_override|✖|BaseRule.config|
|mattermost_msg_pretext|✖|BaseRule.config|
|mattermost_msg_color|〇||
|mattermost_msg_fields|✖|BaseRule.config|

---

**Telegram**

| name | UI | Remark |
|:-----|:--:|--------|
|telegram_bot_token|✖|BaseRule.config|
|telegram_room_id|〇||
|telegram_api_url|✖|default value 'api.telegram.org'|
|telegram_proxy|✖|BaseRule.config|
|telegram_proxy_login|✖|BaseRule.config|
|telegram_proxy_pass|✖|BaseRule.config|

---

**GoogleChat**

Support 1.4.0～

| name | UI | Remark |
|:-----|:--:|--------|
|googlechat_webhook_url|〇||
|googlechat_format|〇||
|googlechat_header_title|〇||
|googlechat_header_subtitle|✖|BaseRule.config|
|googlechat_header_image|✖|BaseRule.config|
|googlechat_footer_kibanalink|✖|BaseRule.config|

---

**PagerDuty**

Not Support

---

**PagerTree**

Support 1.3.0～

| name | UI | Remark |
|:-----|:--:|--------|
|pagertree_integration_url|〇||
|pagertree_proxy|✖|BaseRule.config|
---

**Exotel**

Support 1.4.0～

| name | UI | Remark |
|:-----|:--:|--------|
|exotel_account_sid|〇||
|exotel_auth_token|〇||
|exotel_to_number|〇||
|exotel_from_number|〇||
|exotel_message_body|〇||

---

**Twilio**

Support 1.3.0～

| name | UI | Remark |
|:-----|:--:|--------|
|twilio_account_sid|〇||
|twilio_auth_token|〇||
|twilio_to_number|〇||
|twilio_from_number|〇||

---

**VictorOps**

Support 1.5.0～

| name | UI | Remark |
|:-----|:--:|--------|
|victorops_api_key|〇||
|victorops_routing_key|〇||
|victorops_message_type|〇||
|victorops_entity_id|〇||
|victorops_entity_display_name|〇||
|victorops_proxy|✖|BaseRule.config|

---

**Gitter**

Support 1.1.0～

| name | UI | Remark |
|:-----|:--:|--------|
|gitter_webhook_url|✖|BaseRule.config|
|gitter_msg_level|〇||
|gitter_proxy|✖|BaseRule.config|

---

**ServiceNow**

Support 1.5.1～

| name | UI | Remark |
|:-----|:--:|--------|
|username|〇||
|password|〇||
|servicenow_rest_url|〇||
|short_description|〇||
|comments|〇||
|assignment_group|〇||
|category|〇||
|subcategory|〇||
|cmdb_ci|〇||
|caller_id|〇||
|servicenow_proxy|✖|BaseRule.config|

---

**Debug**

Not Support

---

**Stomp**

Support 1.5.0～

| name | UI | Remark |
|:-----|:--:|--------|
|stomp_hostname|〇|default 'localhost'|
|stomp_hostport|〇|default '61613'|
|stomp_login|〇|default 'admin'|
|stomp_password|〇|default 'admin'|
|stomp_destination|〇|default '/queue/ALERT'|
|stomp_ssl|✖|default False<br>BaseRule.config|

---

**Alerta**

Support 1.8.0～

| name | UI | Remark |
|:-----|:--:|--------|
|alerta_api_url|〇||
|alerta_api_key|〇||
|alerta_timeout|✖|BaseRule.config|
|alerta_use_match_timestamp|✖|BaseRule.config|
|alerta_use_qk_as_resource|✖|BaseRule.config|
|alerta_api_skip_ssl|✖|BaseRule.config|
|alert_missing_value|✖|BaseRule.config|
|alerta_severity|〇||
|alerta_resource|〇||
|alerta_environment|✖|BaseRule.config|
|alerta_origin|✖|BaseRule.config|
|alerta_service|✖|BaseRule.config|
|alerta_text|〇||
|alerta_type|✖|BaseRule.config|
|alerta_event|〇||
|alerta_correlate|✖|BaseRule.config|
|alerta_tags|〇||
|alerta_group|〇||
|alerta_attributes_keys|✖|BaseRule.config|
|alerta_attributes_values|✖|BaseRule.config|
|alerta_value|✖|BaseRule.config|

---

**HTTP POST**

| name | UI | Remark |
|:-----|:--:|--------|
|http_post_url|〇||
|http_post_proxy|✖|BaseRule.config|
|http_post_payload|✖|BaseRule.config|
|http_post_static_payload|✖|BaseRule.config|
|http_post_all_values|✖|BaseRule.config|
|http_post_headers|✖|BaseRule.config|
|http_post_timeout|✖|BaseRule.config|

---

**Line Notify**

Support 1.1.0～

| name | UI | Remark |
|:-----|:--:|--------|
|linenotify_access_token|〇||

---

**theHive**

Support 1.7.0～

| name | UI | Remark |
|:-----|:--:|--------|
|hive_connection|✖|BaseRule.config|
|hive_alert_config|〇||
|hive_observable_data_mapping|✖|BaseRule.config|

---

**Zabbix**

Support 1.2.0～

| name | UI | Remark |
|:-----|:--:|--------|
|zbx_sender_host|✖|BaseRule.config|
|zbx_sender_port|✖|BaseRule.config|
|zbx_host|〇||
|zbx_key|〇||