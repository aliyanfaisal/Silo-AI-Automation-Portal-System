# Security and access

[Back to README](../README.md)

## Signed requests

Every request between the dashboard and a portal is signed.

- The signature covers the method, the path, a timestamp and a hash of the body.
- Requests older than 5 minutes are rejected.
- Binding the method and path stops a captured request from being replayed against a different endpoint.

## Keys

- Each website has its own key ID and secret.
- The secret is shown once, when the key is issued.
- The dashboard stores the secret encrypted.
- A key can be rotated or revoked at any time from the dashboard.
- Stopping the connector revokes its key and wipes its credentials.

## AI provider keys

Provider keys are stored encrypted. The interface shows only the last 4 characters. Keys are never written to logs or to the repository.

## Roles and access

Access has two independent parts. The role decides what a person can do. The site assignment decides where.

| Role | Can do |
|---|---|
| Admin | Everything, on every site. Cannot be edited or deleted. |
| Site manager | Work on the assigned sites: view, create, edit, publish and delete pages |
| Author | Create and edit pages on the assigned sites. Cannot publish or delete. |

- Custom roles can be built from a fixed set of permissions.
- A person can never grant more than they hold, so a user manager cannot create an admin.
- An admin cannot delete themselves, and the last admin cannot be demoted.
- Public registration is off. Users are added by people with permission to do so.
- Policies check every action, and every permission is also available as a gate in the interface.

## On the portal

- All output is escaped. Page content is the one intentional HTML and is sanitized when it arrives.
- Admin actions need the WordPress manage-options right and a nonce.
- The plugin makes no outbound requests except to the saved dashboard address.

## Safe by default

Pause and stop on a portal never take published pages offline. Only an explicit unpublish from the dashboard removes a page.

Next: [WordPress connector](connector.md).
