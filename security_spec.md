# Security Specification - Czysty Start

## 1. Data Invariants
- A user can only create and manage their own profile in `/users/{userId}`.
- A user can only create and read their own `moods` entries.
- `posts` are public for reading, but only the author can create them.
- `likes` on posts can only be incremented (this actually needs a more complex structure for real security, but for now we'll focus on the content. Ideally, likes would be a subcollection).
- `createdAt` and `updatedAt` (if used) must be server timestamps.
- IDs must be valid.

## 2. The Dirty Dozen Payloads (Red Team Test Cases)

1. **Identity Spoofing (Users)**: Create `/users/victim-id` with `userId` = `attacker-id`.
2. **Profile Hijacking**: Update `/users/victim-id` as another user.
3. **Privilege Escalation**: Adding an `isAdmin: true` field to a user profile.
4. **Mood PII Leak**: Reading `moods` entries of another user.
5. **Mood Injection**: Creating a `mood` entry for another user.
6. **Community Content Spoofing**: Posting a message with another user's `authorName` and `userId`.
7. **Post Deletion by Non-Author**: Deleting someone else's post.
8. **Massive Payload**: Posting a 1MB string into the `content` field.
9. **Invalid ID Poisoning**: Using a 2KB string as a document ID.
10. **State Shortcutting**: Updating `likes` directly by 1000 in one go (Note: current schema allows this, but should be increment).
11. **Time Travel**: Providing a client-side timestamp for `createdAt`.
12. **Shadow Field Attack**: Adding a `verified: true` field to a post.

## 3. Test Runner Plan
We will use Firestore Security Rules to block these.
- `isValidId()` for all ID path variables.
- `isOwner()` for user-private data.
- `isValid[Entity]()` for all writes.
- `affectedKeys().hasOnly()` for all updates.
