# SocketRelay Message Integrity Fix

## What Shipped

Fixed a bug in SocketRelay where message text could be altered during idempotent retries. When a SocketRelay request needed to be sent again, the original message content is now preserved exactly as written.

## Why It Matters

Your words matter. When you send a message through SocketRelay to connect with someone, that message should arrive unchanged. This fix ensures your message stays exactly as you wrote it, no matter how many times the system needs to deliver it safely.
