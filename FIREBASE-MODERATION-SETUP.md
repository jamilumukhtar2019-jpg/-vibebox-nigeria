# VIBEBOX Firebase moderation rules (merge-in guide)

This is a **focused rules fragment**, not a replacement for your existing Realtime Database rules. Keep all existing rules for profiles, posts, chats, friend requests, follows, support tickets, and other features. Merge these paths into the existing top-level `rules` object in Firebase Console → Realtime Database → Rules.

## Moderator role lookup

The app checks `adminUsers/<your-auth-uid>` and grants the moderation screen only when the value is exactly boolean `true`.

Add your own Firebase Authentication UID in Realtime Database data:

```json
{
  "adminUsers": {
    "PASTE_YOUR_FIREBASE_AUTH_UID_HERE": true
  }
}
```

Do not use an email address as the key. Keep `adminUsers` writable only by a trusted project owner using the Firebase Console.

## Rules fragment

Merge these child rules into the existing `rules` object. Do not paste this fragment over your complete ruleset.

```json
{
  "adminUsers": {
    "$uid": {
      ".read": "auth != null && auth.uid === $uid",
      ".write": false
    }
  },
  "reports": {
    ".read": "auth != null && root.child('adminUsers').child(auth.uid).val() === true",
    "$reportId": {
      ".write": "auth != null && !data.exists() && newData.hasChildren(['reporterUid','targetType','targetId','targetOwnerUid','reason','status','createdAt']) && newData.child('reporterUid').val() === auth.uid && newData.child('status').val() === 'pending' && newData.child('reason').isString() && newData.child('reason').val().length >= 4 && newData.child('reason').val().length <= 500",
      ".validate": "newData.hasChildren(['reporterUid','targetType','targetId','targetOwnerUid','reason','status','createdAt']) && newData.child('targetType').isString() && newData.child('targetId').isString() && newData.child('targetOwnerUid').isString() && newData.child('createdAt').isNumber()"
    }
  }
}
```

## Important checks

- The moderation screen currently displays reports only; it does not change report status or delete content.
- A member can create a report only for themselves as the reporter. Existing reports cannot be edited or overwritten by clients.
- Only accounts whose `adminUsers/<uid>` value is boolean `true` can read the report queue.
- A moderator's role lookup works only if the `adminUsers/$uid` read rule is merged correctly.
- Test with two accounts: an ordinary account should be unable to read `reports`; the moderator account should be able to read it.
- Realtime Database rules are enforced by Firebase, not by hiding buttons in the website. Never rely on the page's role check as the security boundary.
- Review your complete existing rules before publishing. A parent-level `.read` or `.write` rule elsewhere can override more restrictive child rules.
