# Meeting Bot MVP Tutorial

A minimal system where anyone can invite a bot to their Google Meet and receive a transcript by email.

## How it works

1. User invites `meetingbot@yourdomain.com` to a Google Calendar event with a Meet link
2. Mailgun receives the calendar invite email, forwards to your n8n webhook
3. n8n parses the invite, schedules a Recall.ai bot to join at the meeting time
4. Bot joins the meeting (organizer admits it), records and transcribes via Deepgram
5. When transcription is complete, Recall.ai calls your n8n webhook
6. n8n emails the transcript back to the organizer

No deduplication. No auth. Every invite spawns a bot.

---

## Prerequisites

- n8n instance (you have this)
- Mailgun account with a domain you control
- Recall.ai account with API key
- SMTP credentials for sending emails (Mailgun works for this too)

---

## Step 1: Set up Mailgun inbound routing

### 1.1 Create a receiving address

In Mailgun dashboard → Receiving → Create Route:

- **Expression type:** Match Recipient
- **Recipient:** `meetingbot@yourdomain.com`
- **Actions:** Store and notify
- **Webhook URL:** (you'll fill this in after creating the n8n workflow)

### 1.2 Verify your domain can receive email

Mailgun requires MX records for inbound. Follow their DNS setup if not already done.

---

## Step 2: Create the Recall.ai webhook endpoint in n8n

We'll create this flow first because Recall needs the webhook URL when you configure your account.

### 2.1 Create a new workflow: "Recall Webhook Handler"

**Node 1: Webhook**
- Method: POST
- Path: `recall-webhook`
- Response: Immediately respond with 200

Copy the webhook URL — you'll need it for Recall.ai settings.

**Node 2: If**
- Condition: `{{ $json.event }}` equals `bot.transcription_complete`

(This filters to only act on completed transcriptions)

**Node 3: HTTP Request** (fetch transcript)
- Method: GET
- URL: `https://api.recall.ai/api/v1/bot/{{ $json.data.bot_id }}/transcript/`
- Authentication: Header Auth
- Header Name: `Authorization`
- Header Value: `Token YOUR_RECALL_API_KEY`

**Node 4: HTTP Request** (fetch bot details to get organizer email)
- Method: GET
- URL: `https://api.recall.ai/api/v1/bot/{{ $json.data.bot_id }}/`
- Authentication: same as above

**Node 5: Send Email**
- To: `{{ $node["HTTP Request1"].json.metadata.organizer_email }}`
- Subject: `Transcript: {{ $node["HTTP Request1"].json.metadata.meeting_title }}`
- Body: Format the transcript however you like

### 2.2 Configure Recall.ai webhooks

In Recall.ai dashboard → Webhooks:
- Add your n8n webhook URL
- Enable `bot.transcription_complete` event

---

## Step 3: Create the inbound email handler in n8n

### 3.1 Create a new workflow: "Meeting Invite Handler"

**Node 1: Webhook**
- Method: POST
- Path: `mailgun-inbound`
- Response: Immediately respond with 200

Copy this URL → paste it into your Mailgun route from Step 1.

**Node 2: Code** (parse the ICS)

```javascript
// Get the raw email body - Mailgun includes ICS inline or as attachment
const body = $input.first().json;

// Try to find ICS content in body-plain or attachments
let icsContent = body['body-plain'] || '';

// Extract Google Meet URL
const meetRegex = /https:\/\/meet\.google\.com\/[a-z-]+/gi;
const meetMatch = icsContent.match(meetRegex);

if (!meetMatch) {
  throw new Error('No Google Meet link found');
}

// Extract DTSTART (handles both formats)
// Format 1: DTSTART:20250115T140000Z
// Format 2: DTSTART;TZID=Europe/Berlin:20250115T140000
const dtstartRegex = /DTSTART[^:]*:(\d{8}T\d{6}Z?)/;
const dtstartMatch = icsContent.match(dtstartRegex);

if (!dtstartMatch) {
  throw new Error('No start time found');
}

// Parse the datetime
let startTime = dtstartMatch[1];
// If no Z suffix, assume UTC for simplicity (not quite right but MVP)
if (!startTime.endsWith('Z')) {
  startTime += 'Z';
}

// Convert to ISO8601
const isoTime = startTime.replace(
  /(\d{4})(\d{2})(\d{2})T(\d{2})(\d{2})(\d{2})Z/,
  '$1-$2-$3T$4:$5:$6Z'
);

// Extract organizer email
const fromEmail = body.from || body.sender || '';
const emailMatch = fromEmail.match(/[\w.-]+@[\w.-]+/);
const organizerEmail = emailMatch ? emailMatch[0] : fromEmail;

// Extract subject/title
const subject = body.subject || 'Meeting';

return {
  meeting_url: meetMatch[0],
  join_at: isoTime,
  organizer_email: organizerEmail,
  meeting_title: subject.replace(/^(Invitation|Invite):\s*/i, '')
};
```

**Node 3: HTTP Request** (create Recall bot)
- Method: POST
- URL: `https://api.recall.ai/api/v1/bot/`
- Authentication: Header Auth
- Header Name: `Authorization`
- Header Value: `Token YOUR_RECALL_API_KEY`
- Body (JSON):

```json
{
  "meeting_url": "{{ $json.meeting_url }}",
  "join_at": "{{ $json.join_at }}",
  "bot_name": "Meeting Bot",
  "transcription_options": {
    "provider": "deepgram"
  },
  "metadata": {
    "organizer_email": "{{ $json.organizer_email }}",
    "meeting_title": "{{ $json.meeting_title }}"
  }
}
```

### 3.2 Activate the workflow

Turn it on. Test by inviting `meetingbot@yourdomain.com` to a test meeting.

---

## Step 4: Test the full flow

1. Create a Google Calendar event with a Google Meet link
2. Invite `meetingbot@yourdomain.com`
3. Check n8n executions — you should see the invite processed
4. At meeting time, start the Meet
5. Admit "Meeting Bot" when it appears in the lobby
6. Talk for a minute, then end the meeting
7. Wait a few minutes for transcription
8. Check your email for the transcript

---

## Troubleshooting

### Bot doesn't appear
- Check n8n execution logs for the invite handler
- Verify the Meet URL was extracted correctly
- Check Recall.ai dashboard for scheduled bots

### No transcript email
- Check n8n execution logs for the Recall webhook handler
- Verify the webhook is configured in Recall.ai
- Check Recall.ai dashboard for transcription status

### ICS parsing fails
- Google sometimes puts the Meet link in `X-GOOGLE-CONFERENCE` header
- Check the raw Mailgun payload in n8n to see the actual format
- Adjust the regex in the Code node accordingly

---

## What this MVP doesn't do

- **Deduplication:** Every invite creates a new bot (even updates/reschedules)
- **Cancellation handling:** Cancelled meetings still spawn bots
- **Authentication:** Anyone can use it
- **Timezone handling:** Assumes UTC or Z-suffix times
- **Error notifications:** Silent failures

All fixable, but not needed for MVP.

---

## Cost considerations

- **Recall.ai:** Check their per-minute pricing for bot time + transcription
- **Mailgun:** Free tier probably covers this
- **n8n:** Self-hosted, so just your server costs

---

## Next steps (post-MVP)

1. Handle `METHOD:CANCEL` to avoid orphan bots
2. Add UID tracking to handle reschedules
3. Store transcripts in Nextcloud
4. Better transcript formatting (speaker labels, timestamps)
5. Allowlist domains for spam prevention