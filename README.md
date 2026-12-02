# Issue Recycle Bin & Trash Restore for Jira — Official Documentation

**Vendor:** Axon Studio  
**Support Email:** zhangyinruizhang@gmail.com  
**Support Portal:** https://github.com/zhangyinruizhang-lgtm/axon-studio-legal/issues  
**Support Hours:** Monday – Friday, 09:00 AM – 06:00 PM (GMT+8 / UTC+8)

---

## 📖 1. Overview
Jira Cloud does not provide a native recycle bin—when an issue is deleted, its data is permanently lost. **Issue Recycle Bin & Trash Restore for Jira** automatically captures real-time snapshots of your Jira issues and moves accidentally deleted issues into a centralized Admin Recycle Bin for 1-click recovery.

---

## 🚀 2. Setup & Installation Guide
1. Log in to your Jira Cloud instance as a **Jira Administrator**.
2. Navigate to **Apps** -> **Explore more apps** in the top navigation bar.
3. Search for **Issue Recycle Bin & Trash Restore for Jira** and click **Try it free** / **Get app**.
4. **Zero Configuration Required:** Once installed, automatic issue protection starts immediately in the background. No external API keys, webhooks, or server configurations are required.

---

## 🛠️ 3. How to Configure & Use the App

### 3.1 Automatic Real-Time Snapshot Protection
- Whenever any issue in your Jira site is **Created** (`avi:jira:created:issue`) or **Updated** (`avi:jira:updated:issue`), the app automatically stores an encrypted snapshot of the issue's core fields (`Key`, `Summary`, `Description`, `Issue Type`, `Project`, and `Priority`) inside your Jira instance's native Atlassian Forge Key-Value Store (`@forge/kvs`).

### 3.2 Accessing the Issue Recycle Bin
1. Click the **Settings Gear Icon (⚙️)** in the top-right corner of Jira.
2. Select **Marketplace apps** (or **Apps**).
3. In the left sidebar under the **Apps** section, click **Issue Recycle Bin**.

### 3.3 Restoring a Deleted Issue (1-Click Recovery)
1. When a user deletes an issue in Jira (`avi:jira:deleted:issue`), it automatically appears in the **Issue Recycle Bin** table with its `Original Key`, `Project`, `Summary`, `Issue Type`, and `Deleted At` timestamp.
2. Locate the deleted issue you wish to recover and click the blue **Restore** button in the `Actions` column.
3. The app will automatically recreate the issue inside its original Jira project with its backed-up Summary, Description, and Issue Type, and display a confirmation banner showing the newly created Issue Key.

### 3.4 Permanently Purging Deleted Records
- To permanently remove a record from the Recycle Bin for compliance or storage cleanup, click the red **Delete Permanently** button next to the item.
- Click the **Refresh** button in the top-right corner of the table at any time to reload the latest deleted items.

---

## 🔒 4. Privacy Policy & Data Security (100% Runs on Atlassian)
- **Zero Data Egress:** This app is built 100% natively on Atlassian Forge. It does NOT transmit, store, or process any data outside of Atlassian's cloud infrastructure.
- **Data Storage:** All issue snapshots and deleted issue backups reside strictly within your Jira site's encrypted Forge Key-Value Store (`@forge/kvs`).
- **Personal Data:** We do not collect or sell any personally identifiable information (PII) on external servers.
