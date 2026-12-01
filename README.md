# Jira Integration

_Cyble Documentation Team — 8 June 2026_

## Contents

- [About this Article](#about-this-article)
- [Prerequisites](#prerequisites)
- [Jira Integration](#jira-integration-1)
  - [Step 1: Installation](#step-1-installation)
  - [Step 2: Configuration](#step-2-configuration)
  - [Step 3: Sync and Configure Epic and Bug Fields](#step-3-sync-and-configure-epic-and-bug-fields)
  - [Step 4: Verification – View Epics and Alerts](#step-4-verification--view-epics-and-alerts)
- [Bi-directional Sync](#bi-directional-sync)
- [Modify Existing Configuration](#modify-existing-configuration)
- [Troubleshooting](#troubleshooting)
- [FAQs](#faqs)

## About this Article

Jira is a proprietary issue-tracking and project management software developed by Atlassian. It is used widely to manage tasks, projects and workflows, including bug tracking and agile methodologies.

The Jira Vision Connector is a Forge app that integrates Cyble Vision security alerts directly into the configured Jira workspace. It automatically creates and manages Jira tickets from Vision alerts, which makes tracking and resolving alerts in Jira more efficient, accurate and centralized. The app keeps both platforms in sync in both directions. The app can:

- Automatically fetch security alerts from the Cyble Vision API
- Create Jira Epics for services and Bug tickets for alerts
- Link alerts to their corresponding services in a hierarchical structure
- Sync status changes between Jira and Vision in real time
- Use configurable sync intervals and severity filters
- Retry failed calls automatically for reliability

This article covers installing and configuring the Connector app, along with troubleshooting scenarios and FAQs.

## Prerequisites

1. **Vision API Key** — generate one from the Cyble Vision platform:
   1. Log in to the Cyble Vision platform with valid credentials.
   2. Navigate to **Utilities > Access APIs** in the left navigation pane.
   3. Click **Generate Key** in the top right corner of the page.
   4. Enter a suitable alias in the pop-up (for example, `For Jira App Integration`) and click **Generate**.
   5. Copy the API key that is displayed. The key value is shown only once.
2. **Jira Access** — the user installing the app must have Jira **Admin** access.
3. **Jira Project Key** — the key identifies the Jira project and ensures tickets are created only under that project. To obtain it:
   1. Click **Space settings** for the project (from the `...` menu next to the space in the sidebar).
   2. Copy the displayed **Space key** (for example, `JCA`).

## Jira Integration

This section covers installation and verification of the Jira and Vision integration.

### Step 1: Installation

Install the app from the Atlassian Marketplace:

1. Log in to your Jira Cloud instance as an admin user.
2. In the top navigation, click **Apps > Explore more apps**.
3. Search for **Vision Alert Manager** and open the app listing.
4. Click **Get app**, then confirm the installation and accept the requested permissions.
5. Wait for the confirmation that the app was installed. The app now appears under **Settings > Marketplace apps > Vision Alert Manager**.

You can also install the app from the Atlassian Marketplace website at <https://marketplace.atlassian.com> by searching for **Vision Alert Manager** and choosing your Jira site.

### Step 2: Configuration

1. Log in to the Jira Cloud instance as an admin user.
2. Navigate to **Settings > Marketplace apps > Vision Alert Manager**.
3. In **Customer Configuration**, provide the following:

   | Field | Description | More Information |
   |---|---|---|
   | Vision API Key | API key obtained from Vision. See [Prerequisites](#prerequisites). | Required |
   | Retry Count | Number of retry attempts when an API call fails (for example, network errors or rate limiting). | Default: 3 |
   | Retry Interval (seconds) | Delay between retry attempts, in seconds. | Default: 3 seconds |
   | Jira Project Key | Project key obtained from Jira. See [Prerequisites](#prerequisites). | Default: `JCM` |
   | Alert Severity Filter | Severity levels of alerts to fetch from Vision. Available values: Low, Medium, High. | Default: all selected |
   | Services | Vision services to integrate, selected from the list. | Optional. If none are selected, all services are synced. |
   | Synchronization Interval | How often alerts are synced between Vision and Jira. Allowed values: Every 5 mins, Every 60 mins. | Default: Every 5 mins |

4. Click **Save Configuration**.

### Step 3: Sync and Configure Epic and Bug Fields

1. In the Jira Cloud instance, navigate to **Settings > Marketplace apps > Vision Alert Manager**.
2. Scroll down to **Epic & Bug Field Configuration**.
3. Click **Sync Epic & Bug Fields from Jira** to fetch the custom required fields for Epic and Bug from the Jira project.
4. Set the required **Value** for a field under **Epic Fields** or **Bug Fields** and click **Save**.

   Each row shows the Project Key, Field Name, Field Key (for example, `customfield_10244`), Type (option, date, number), whether it is Enabled, its Allowed Values, and the configured Value.
5. Repeat step 4 for every field under Epic Fields and Bug Fields.
6. The configured values are applied when Epics and Bugs are created in Jira for Vision alerts.
7. Because of Jira's character limit, some Vision fields are not included in the bug description for these services:
   - Compromised Files
   - Pastesite
   - Asset SSL Expiry
   - I2P Links
   - Social Media Monitoring
   - Darkweb Data Exposures
   - Darkweb Marketplaces
   - Tor Links
   - Cybercrime Forum
   - Bitbucket

### Step 4: Verification – View Epics and Alerts

1. **View Epics**
   1. Navigate to **Projects** in the top navigation pane.
   2. Click **Filters** or **Issues** in the left navigation.
   3. Enter this query in the search bar:
      ```
      project = <Project_Key> AND type = Epic
      ```
   4. Each Epic corresponds to a Vision service configured in Step 2, and has the same name as that service (for example, _Data Exposures_, _Leaked Credentials_).
   5. Click an Epic to view more information.
2. **View Bugs**
   1. Navigate to **Projects** in the top navigation pane.
   2. Click **Filters** or **Issues** in the left navigation.
   3. Enter this query in the search bar:
      ```
      project = <Project_Key> AND type = Bug
      ```
   4. Each Bug corresponds to an alert reported in Vision.

## Bi-directional Sync

Updates to alerts and bugs sync in both directions: an update to an alert on the Cyble Vision platform is reflected in the corresponding Jira bug, and vice versa.

The Priority of a Jira Bug maps to the Severity of the corresponding Vision alert. Jira Bug statuses map to Vision alert statuses as follows:

| Jira Bug Status | Vision Alert Status |
|---|---|
| Done, Closed, Resolved | `REVIEWED` |
| In Progress, Active | `IN_PROGRESS` |
| Any other status | `UNREVIEWED` |

## Modify Existing Configuration

1. Log in to the Jira Cloud instance as an admin user.
2. Navigate to **Settings > Marketplace apps > Vision Alert Manager**.
3. Click **Edit Configuration**.
4. Make your changes and click **Update Configuration**.

## Troubleshooting

### Sync Verification

1. In Jira, open a Bug created by the app and change its status (for example, to **Done**).
2. Wait a few minutes for the change to sync.
3. In Cyble Vision, open the corresponding alert and check that its status has changed to match (for example, **REVIEWED**). See [Bi-directional Sync](#bi-directional-sync) for the status mapping.

### Database Connection Verification

1. Log in to Jira.
2. Navigate to **Apps > Vision Alert Manager**.
3. Click **Load Alerts**.
4. Check that the sync status column shows **SUCCESS**.
5. Ensure that the last sync time is recent.

## FAQs

**Why are the Vision alerts not displayed in Jira?**

Check that the configured API Key and Project Key are correct in Jira, and that the associated service is selected in the configuration.

**What happens when the sync fails?**

The app retries automatically, up to 3 times. If the sync still fails, contact the Vision team to check the logs.
