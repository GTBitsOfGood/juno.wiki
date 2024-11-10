> [!WARNING]
> This page is still under active development and is subject to change. 

This guide will walk you through the steps required to integrate Juno’s email microservice into your project. By following this documentation, your team will be able to set up, configure, and send emails directly through Juno’s API.

The [Juno Documentation(https://linktoprivatenotion.com) serves as a way to make HTTP requests to Juno without the need for an SDK or CLI. When a new release of Juno is deployed, all documentation will be automatically regenerated to ensure it stays up to date.

### Prerequisites

1. **Access to Juno**: Ensure you have access to the Juno API. You’ll need an API key specific to your project to interact with the email service.
2. **Project Registration**: Your project should already be registered in Juno. If it’s not, please refer to the [Infra Project Registration Guide](https://www.notion.so/Infra-Project-Registration-Guide-External-a256b53789b444aa9d93a3caf27bff88?pvs=21) to get set up.
3. **API Key**: You will need an API key generated for your project. This key allows you to authenticate API requests.

### Step 1: Setup Juno Email Services

First, you need to connect your **SendGrid API key** to Juno. This allows Juno to make email API requests through your SendGrid account.

- **Using Juno API:** Send a `POST` request to `/email/setup` using [Juno Documentation deployment](https://linktoprivatenotion.com).
- **Easier Option:** Do this directly in the **SendGrid portal**.
    - Until Juno has its own admin dashboard, we recommend using the SendGrid portal as it’s more user-friendly, but this process works the same on Juno’s end.

### Step 2: Register Your Domain

To prevent your emails from being marked as spam, you need to register your domain.

- **Using Juno API:** Send a `POST` request to `/email/register-domain` using [Juno Documentation deployment](https://linktoprivatenotion.com).
- **Easier Option:** You can also do this in the **SendGrid portal**, as it is more user friendly

### Step 3: Register Your Sender Address

Next, you need to register the sender email address that will appear in the "From" field of your emails.

- **Using Juno API:** Send a `POST` request to `/juno/email/sender/register` using [Juno Documentation deployment](https://linktoprivatenotion.com).

### Step 4: Basic Email Configuration

Juno’s email service requires minimal setup to start sending emails. Emails are automatically scoped to your project and environment based on the API key used.

**Required Parameters**:

- **Recipients**: A list of recipient objects, each containing an email address and optionally a name. This is represented by the `EmailRecipient` message in the request.
- **Sender**: The sender's email address and optionally a name. This is represented by the `SenderInfo` message.
- **Subject:** The subject of the email
- **Content**: A list of content objects, where each object specifies the type (e.g., `text/html`) and the value (e.g., the body of the email). This is represented by the `EmailContent` message.
    
    **Example Request Body:**
    
    ```json
    {
      "recipients": [
        {
          "email": "recipient@example.com",
          "name": "Recipient Name"
        },
        {
          "email": "secondrecipient@example.com",
          "name": "Second Recipient Name"
        }
      ],
      "sender": {
        "email": "noreply@yourcompany.com",
        "name": "Your Company"
      },
      "subject": "Email Subject",
      "content": [
        {
          "type": "text/plain",
          "value": "Hello! Thanks for signing up."
        },
        {
          "type": "text/html",
          "value": "<p>Hello! Thanks for signing up.</p>"
        }
      ]
    }
    ```
    

### Step 5: Optional Parameters

- **Attachments**: Juno’s API supports attaching files any [MIME type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types) to emails, which can be useful for sending documents, images, or other media. You can include attachments by adding an attachments field in the request body. Each attachment should be represented as an object containing the filename, content type, and base64-encoded content of the file.
    
    ```json
    "attachments": [
        {
          "filename": "document.pdf",
          "type": "application/pdf",
          "content": "JVBERi0xLjQKJdDUxdgKMSAwIG9iaiAKPDwvQXR0... (base64-encoded content)"
        },
        {
          "filename": "image.png",
          "type": "image/png",
          "content": "iVBORw0KGgoAAAANSUhEUgAAAOEAAADh...(base64-encoded content)"
        }
      ]
    ```
    
    - **filename**: The name of the file to be attached (e.g., `document.pdf` or `image.png`).
    - **type**: The MIME type of the file (e.g., `application/pdf` or `image/png` ).
    - **content**: The file's content encoded as a base64 string. You need to convert your file to base64 before including it in the request.
- **CC/BCC**: Juno's API supports CC/BCC recipients when sending an email.
    
    ```json
    {
      "cc": [
        {
          "email": "cc-recipient@example.com",
          "name": "CC Recipient Name"
        },
        {
          "email": "cc-recipient-2@example.com",
          "name": "Second CC Recipient Name"
        }
      ],
      "bcc": [
        {
          "email": "bcc-recipient@example.com",
          "name": "BCC Recipient Name"
        },
        {
          "email": "bcc-recipient-2@example.com",
          "name": "Second BCC Recipient Name"
        }
      ],
    }
    ```
    

### Step 6: Send an Email Using the API

To send an email through Juno’s API, make a `POST` request to the `/juno/email/send` endpoint.

### Request URL:

```
POST https://juno.bitsofgood.org/juno/email/send
```

### Step 7: Error Handling

Juno’s API returns relevant error messages and HTTP status codes if something goes wrong during the email send process. Most of the endpoints conform to standard HTTP error codes, and the autogenerated API documentation covers specific error details.

Common errors include:

- **400 Bad Request**: The request is missing required fields or contains invalid data.
- **401 Unauthorized**: The API key is invalid or the authentication header is missing.
- **500 Internal Server Error**: A problem occurred on Juno’s side. If this happens, contact support.

For a full list of possible error codes and detailed descriptions, please refer to the [Juno Documentation deployment](https://linktoprivatenotion.com) or contact the infra team for more information.

### Step 7: Testing and Debugging

Always test your integration in a non-production environment. Use the sandbox mode (if available) for testing before going live. If you encounter errors, check the error messages returned by Juno and ensure the API key and parameters are correct.

### Step 8: Support

If you encounter any issues or need help, you can reach out through the following channels:

- **Slack**: Join the `#gt-infra-support` channel for real-time assistance.

### Conclusion

You are now ready to integrate Juno’s email service into your project! For more advanced configurations or questions, refer to the complete API documentation or reach out to the infra team for support.