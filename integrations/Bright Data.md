# Bright Data Integration

> **Note:** This integration has not been fully tested.

## Prerequisites

- An active [Bright Data](https://brightdata.com) account
- Growchief installed and running

## Setup Instructions

### 1. Create an API Key

1. Go to your [Bright Data API Keys](https://brightdata.com/cp/setting) page.
2. Click **Edit Key Config** for your API key.
3. Set **Permission** to **Admin**.
4. Enable the **Unlimited** option.
5. Click **Save** and copy your API key for later use.

### 2. Find Your Account ID

1. Visit your [Customer Info](https://brightdata.com/cp/setting/customer_details) page.
2. Copy your **Account ID** for later use.

### 3. Configure Growchief

1. Open your `docker-compose.yml` file.
2. In the Growchief environment section, add the following lines (replace with your actual values):

    ```
    BRIGHTDATA_CUSTOMER="YOUR_ACCOUNT_ID"
    BRIGHTDATA_API_KEY="YOUR_API_KEY"
    ```

### 4. Restart Growchief

Restart the application to apply the changes:

```
docker compose up -d
```

Growchief should now be configured to use BrightData