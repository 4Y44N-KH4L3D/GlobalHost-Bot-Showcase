---
title: GlobalHost Public API
description: Read-only API documentation for published GlobalHost developer profiles.
---

# GlobalHost Public API

The GlobalHost Public API provides read-only access to developer profiles that members have chosen to publish through the Discord server.

**Base URL:** [https://api.4y44nkh4l3d.dev](https://api.4y44nkh4l3d.dev)

- [Interactive API reference](https://api.4y44nkh4l3d.dev/api/docs)
- [OpenAPI schema](https://api.4y44nkh4l3d.dev/api/v1/openapi.json)
- [Health check](https://api.4y44nkh4l3d.dev/api/v1/health)

## Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/v1/profiles` | List published profiles |
| `GET` | `/api/v1/profiles/{profile_id}` | Retrieve one published profile |
| `GET` | `/api/v1/profiles/{profile_id}/images/{image_type}` | Retrieve a published banner or badge image |
| `GET` | `/api/v1/health` | Check API and database availability |

## Profile identity

Each published profile includes identity information sourced from Discord:

- `username`: the member's Discord username.
- `display_name`: the member's current Discord server display name.
- `avatar_url`: the member's Discord avatar URL.
- `id`: the profile identifier, currently the member's Discord user ID.

GitHub is optional. A member can have a published profile without providing a GitHub username.

Identity information is refreshed when the member's profile is accessed through `/profile` in Discord. As a result, a changed Discord name or avatar may not appear in the API until the next profile access.

## List profiles

```http
GET https://api.4y44nkh4l3d.dev/api/v1/profiles
```

The endpoint returns published profiles with pagination metadata. The default page size is 20 and the maximum is 50.

Supported query parameters:

| Parameter | Description |
| --- | --- |
| `q` | Search usernames, display names, GitHub, profile text, skills, languages, projects and links |
| `language` | Filter by programming language |
| `skill` | Filter by skill |
| `limit` | Number of results, from 1 to 50 |
| `offset` | Number of results to skip |

Example:

```http
GET https://api.4y44nkh4l3d.dev/api/v1/profiles?q=python&limit=20
```

## Retrieve a profile

Use the profile's `id` from the list response:

```http
GET https://api.4y44nkh4l3d.dev/api/v1/profiles/807730538205937745
```

A profile is only returned while it is published. Unpublished profiles are not included in list or detail responses.

## JavaScript example

```js
const response = await fetch(
  'https://api.4y44nkh4l3d.dev/api/v1/profiles?limit=20'
);

if (!response.ok) {
  throw new Error(`GlobalHost API returned HTTP ${response.status}`);
}

const result = await response.json();

for (const profile of result.data) {
  console.log(profile.display_name, profile.username, profile.avatar_url);
}
```

## Example profile response

```json
{
  "id": "807730538205937745",
  "username": "example-user",
  "display_name": "Example Developer",
  "avatar_url": "https://cdn.discordapp.com/avatars/...",
  "github": null,
  "languages": "Python, JavaScript",
  "skills": "FastAPI, SQLite",
  "about": "Building useful software.",
  "images": {},
  "projects": [],
  "links": []
}
```

The example is abbreviated. Consult the [interactive API reference](https://api.4y44nkh4l3d.dev/api/docs) for the complete response schema.

## Usage notes

- The API is read-only. It does not create or edit profiles.
- Only published profiles are returned.
- No API key is required.
- Responses are JSON and can be styled by your own website, application or bot.
- Profile fields may be `null` or empty when a member has not filled them in.
