# Quick Start Guide

Get up and running with Silly Sim Tracker in minutes!

## Creating Your First Tracker Card

### 1. Write a Message with Tracking Data

In any chat, add a message with a sim codeblock:

```sim
{
  "worldData": {
    "current_date": "2025-08-10",
    "current_time": "14:30"
  },
  "characters": [
    {
      "name": "Alice",
      "hp": 75,
      "mp": 50,
      "level": 5
    }
  ]
}
```

### 2. Send the Message

When you send the message, a tracker card will automatically appear below it!

### 3. See It in Action

The card will display:
- Character name (Alice)
- Current date and time
- HP: 75
- MP: 50
- Level: 5

## Customizing Your Cards

### Change the Card Color

In your JSON data, add a background color:

```sim
{
  "worldData": {
    "current_date": "2025-08-10",
    "current_time": "14:30"
  },
  "characters": [
    {
      "name": "Alice",
      "hp": 75,
      "mp": 50,
      "bg": "#ff6b6b"  // Coral red color
    }
  ]
}
```

### Try the Built-in Templates

1. Open Silly Sim Tracker settings
2. Try different template options
3. See how your cards change appearance

## Next Steps

- Learn about [custom fields](custom-fields.md) to track what matters to you
- Create [custom templates](templates.md) for your unique style
- Set up [system prompts](system-prompts.md) to automatically generate tracking data