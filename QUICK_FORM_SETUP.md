# Quick Form Setup - Faith Hub Photography

## Option 1: Formspree (Easiest - 5 minutes)

### Step 1: Create Formspree Account
1. Go to [https://formspree.io/](https://formspree.io/)
2. Click "Get Started" and sign up
3. Verify your email

### Step 2: Create New Form
1. Click "New Form"
2. Name it "Faith Hub Photography Contact"
3. Copy the form ID (looks like `xzbqwerty`)

### Step 3: Update Your Website
1. Open `script.js`
2. Find this line: `const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {`
3. Replace `YOUR_FORM_ID` with your actual form ID
4. Save the file

### Step 4: Test
1. Open your website
2. Fill out the contact form
3. Submit it
4. Check your email for the inquiry

---

## Option 2: EmailJS (More Professional)

### Step 1: Create EmailJS Account
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for free account
3. Verify your email

### Step 2: Add Email Service
1. Go to "Email Services" → "Add New Service"
2. Choose Gmail (or your email provider)
3. Follow setup instructions
4. Note your Service ID

### Step 3: Create Email Template
1. Go to "Email Templates" → "Create New Template"
2. Use this template:

**Subject:** New Photography Inquiry from {{from_name}}

**Body:**
```
Name: {{from_name}}
Email: {{from_email}}
Phone: {{phone}}
Service: {{service}}

Message:
{{message}}
```

3. Save and note your Template ID

### Step 4: Get Public Key
1. Go to "Account" → find your Public Key

### Step 5: Update JavaScript
Replace these in `script.js`:
- `YOUR_PUBLIC_KEY` → your public key
- `YOUR_SERVICE_ID` → your service ID  
- `YOUR_TEMPLATE_ID` → your template ID

---

## Option 3: WhatsApp Direct (Immediate Solution)

If you want the form to open WhatsApp directly:

1. Open `script.js`
2. Find the `sendInquiry` function
3. Replace the entire function with:

```javascript
async function sendInquiry(name, email, phone, service, message) {
    const whatsappMessage = `Hi! I'm interested in your photography services.

Name: ${name}
Email: ${email}
Phone: ${phone}
Service: ${service}

Message: ${message}`;

    const whatsappUrl = `https://wa.me/263773146535?text=${encodeURIComponent(whatsappMessage)}`;
    window.open(whatsappUrl, '_blank');
    
    showMessage('Opening WhatsApp... Please send your message there.', 'info');
    setLoadingState(false);
}
```

This will open WhatsApp with a pre-filled message.

---

## Recommended: Start with Formspree

Formspree is the easiest option and works immediately. You can always upgrade to EmailJS later for more customization.

## Need Help?

If you get stuck, the form will show contact information as a fallback, so clients can still reach you directly.

