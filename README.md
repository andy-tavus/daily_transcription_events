# Daily.co Transcription Events Testing

Test app for capturing and displaying Daily.co's transcription events during Tavus conversations.

## Prerequisites

**Important:** Set `enable_closed_captions: true` when creating the conversation via the [Tavus API](https://docs.tavus.io/api-reference/conversations/create-conversation#body-properties-enable-closed-captions).

## How It Works

### 1. Create the Daily Call Object

```javascript
callObject = DailyIframe.createCallObject();
```

### 2. Set Up Transcription Event Listeners

Listen for four key transcription events:

```javascript
// Transcription started
callObject.on('transcription-started', (event) => {
  console.log('Transcription has started', event);
});

// Transcription stopped
callObject.on('transcription-stopped', (event) => {
  console.log('Transcription has stopped', event);
});

// Transcription messages (the actual transcribed text)
callObject.on('transcription-message', (event) => {
  const { text, participantId, timestamp } = event;
  // Display the transcription
});

// Transcription errors
callObject.on('transcription-error', (error) => {
  console.error('Transcription error:', error);
});
```

### 3. Join the Call

```javascript
await callObject.join({ 
  url: roomUrl,
  userName: "Local"
});
```

Once joined, transcription events will fire automatically as participants speak.

## Key Event Properties

### `transcription-message` event contains:
- `text`: The transcribed text
- `participantId`: ID of the speaking participant
- `timestamp`: When the transcription occurred
- `instanceId`: Transcription instance identifier

## References

- [Daily.co Transcription Events](https://docs.daily.co/reference/daily-js/events/transcription-events)
- [Daily.co Transcription Guide](https://docs.daily.co/guides/products/transcription)
- [Tavus Conversations API](https://docs.tavus.io/api-reference/conversations/create-conversation)

