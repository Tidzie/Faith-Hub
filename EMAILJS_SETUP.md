# EmailJS Setup Guide for Faith Hub Photography

This guide will help you set up EmailJS to enable real email sending from your contact form.

## Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

## Step 2: Create Email Service

1. In your EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose your email provider (Gmail, Outlook, etc.)
4. Follow the setup instructions for your chosen provider
5. Note down your **Service ID** (e.g., `service_abc123`)

## Step 3: Create Email Template

1. Go to "Email Templates" in your dashboard
2. Click "Create New Template"
3. Use this template content:

**Subject:** New Photography Inquiry from {{from_name}}

**Body:**
```
Hello Faith Hub Photography Team,

You have received a new photography inquiry:

Name: {{from_name}}
Email: {{from_email}}
Phone: {{phone}}
Service Requested: {{service}}

Message:
{{message}}

Please respond to this inquiry within 24 hours.

Best regards,
Faith Hub Photography Website
```

4. Save the template and note down your **Template ID** (e.g., `template_xyz789`)

## Step 4: Get Your Public Key

1. Go to "Account" in your EmailJS dashboard
2. Find your **Public Key** (e.g., `user_abc123def456`)

## Step 5: Update Your Website

Replace the following placeholders in your `script.js` file:

1. Replace `YOUR_PUBLIC_KEY` with your actual public key
2. Replace `YOUR_SERVICE_ID` with your service ID
3. Replace `YOUR_TEMPLATE_ID` with your template ID

## Step 6: Test the Form

1. Open your website
2. Fill out the contact form
3. Submit it
4. Check your email for the inquiry

## Alternative: Quick Setup with Gmail

If you want to use Gmail:

1. Create a Gmail account for your business
2. In EmailJS, add Gmail as a service
3. Use the Gmail SMTP settings provided by EmailJS
4. Your emails will be sent from your Gmail account

## Troubleshooting

- **Form not sending**: Check browser console for errors
- **Emails not received**: Check spam folder
- **Invalid service ID**: Make sure you copied the correct service ID
- **Template not found**: Verify the template ID is correct

## Security Note

The public key is safe to use in client-side code. EmailJS handles the security on their end.

## Support

If you need help, contact EmailJS support or check their documentation at [https://www.emailjs.com/docs/](https://www.emailjs.com/docs/)

