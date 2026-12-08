# BookShelf API Documentation

**Version:** 1.0.0
**Base URL:** `https://api.bookshelf.example.com/v1`
**Format:** All requests and responses use JSON (`Content-Type: application/json`).

> ⚠️ This is a fictional API created for documentation practice.

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Rate Limits](#rate-limits)
4. [Pagination](#pagination)
5. [Endpoints](#endpoints)
   - [List Books](#list-books)
   - [Get a Book](#get-a-book)
   - [Create a Book](#create-a-book)
   - [Update a Book](#update-a-book)
   - [Delete a Book](#delete-a-book)
   - [List Reviews for a Book](#list-reviews-for-a-book)
   - [Add a Review](#add-a-review)
6. [Data Models](#data-models)
7. [Error Handling](#error-handling)
8. [Changelog](#changelog)

---

## Overview

The BookShelf API lets developers manage a library of books and reader reviews. You can:

- Browse, search, and filter books
- Add, update, and remove books
- Read and post reviews

---

## Authentication

All requests require an API key sent in the `Authorization` header using the Bearer scheme.

```http
Authorization: Bearer YOUR_API_KEY
```

Requests without a valid key return `401 Unauthorized`.

**Example:**

```bash
curl https://api.bookshelf.example.com/v1/books \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Rate Limits

| Plan       | Requests per minute | Requests per day |
|------------|---------------------|------------------|
| Free       | 60                  | 1,000            |
| Pro        | 600                 | 50,000           |
| Enterprise | Custom              | Custom           |

Every response includes these headers:

| Header                  | Description                                   |
|-------------------------|-----------------------------------------------|
| `X-RateLimit-Limit`     | Maximum requests allowed in the current window |
| `X-RateLimit-Remaining` | Requests left in the current window            |
| `X-RateLimit-Reset`     | Unix timestamp when the window resets          |

If you exceed the limit, you will receive `429 Too Many Requests`.

---

## Pagination

List endpoints return paginated results. Use these query parameters:

| Parameter | Type    | Default | Description                       |
|-----------|---------|---------|-----------------------------------|
| `page`    | integer | `1`     | Page number to return             |
| `limit`   | integer | `20`    | Items per page (maximum `100`)    |

Paginated responses include a `meta` object:

```json
"meta": {
  "page": 1,
  "limit": 20,
  "total_items": 134,
  "total_pages": 7
}
```

---

## Endpoints

### List Books

Returns a paginated list of books.

```http
GET /books
```

**Query Parameters**

| Parameter | Type    | Required | Description                                          |
|-----------|---------|----------|------------------------------------------------------|
| `search`  | string  | No       | Search by title or author                            |
| `genre`   | string  | No       | Filter by genre (e.g. `fiction`, `science`)          |
| `year`    | integer | No       | Filter by publication year                           |
| `sort`    | string  | No       | `title`, `-title`, `published_year`, `-published_year` (prefix `-` for descending) |
| `page`    | integer | No       | Page number                                          |
| `limit`   | integer | No       | Items per page                                       |

**Example Request**

```bash
curl "https://api.bookshelf.example.com/v1/books?genre=fiction&limit=2" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response** — `200 OK`

```json
{
  "data": [
    {
      "id": "bk_1001",
      "title": "The Silent River",
      "author": "Amara Okafor",
      "genre": "fiction",
      "published_year": 2019,
      "isbn": "978-0-123456-47-2",
      "pages": 312,
      "average_rating": 4.5,
      "created_at": "2025-03-14T10:22:00Z",
      "updated_at": "2025-06-01T08:15:00Z"
    },
    {
      "id": "bk_1002",
      "title": "Paper Lanterns",
      "author": "Daniel Reyes",
      "genre": "fiction",
      "published_year": 2021,
      "isbn": "978-0-987654-32-1",
      "pages": 278,
      "average_rating": 4.1,
      "created_at": "2025-04-02T12:00:00Z",
      "updated_at": "2025-04-02T12:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 2,
    "total_items": 48,
    "total_pages": 24
  }
}
```

---

### Get a Book

Returns a single book by its ID.

```http
GET /books/{book_id}
```

**Path Parameters**

| Parameter | Type   | Required | Description           |
|-----------|--------|----------|-----------------------|
| `book_id` | string | Yes      | The book's unique ID  |

**Example Request**

```bash
curl https://api.bookshelf.example.com/v1/books/bk_1001 \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response** — `200 OK`

```json
{
  "data": {
    "id": "bk_1001",
    "title": "The Silent River",
    "author": "Amara Okafor",
    "genre": "fiction",
    "published_year": 2019,
    "isbn": "978-0-123456-47-2",
    "pages": 312,
    "average_rating": 4.5,
    "created_at": "2025-03-14T10:22:00Z",
    "updated_at": "2025-06-01T08:15:00Z"
  }
}
```

**Possible Errors:** `401`, `404`

---

### Create a Book

Adds a new book to the library.

```http
POST /books
```

**Request Body**

| Field            | Type    | Required | Description                         |
|------------------|---------|----------|-------------------------------------|
| `title`          | string  | Yes      | Book title (1–200 characters)       |
| `author`         | string  | Yes      | Author's full name                  |
| `genre`          | string  | Yes      | One of: `fiction`, `non-fiction`, `science`, `history`, `biography`, `fantasy` |
| `published_year` | integer | No       | Four-digit year                     |
| `isbn`           | string  | No       | ISBN-13, must be unique             |
| `pages`          | integer | No       | Number of pages (must be > 0)       |

**Example Request**

```bash
curl -X POST https://api.bookshelf.example.com/v1/books \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Stars Over Lagos",
    "author": "Chinedu Eze",
    "genre": "fantasy",
    "published_year": 2024,
    "isbn": "978-1-234567-89-7",
    "pages": 401
  }'
```

**Example Response** — `201 Created`

```json
{
  "data": {
    "id": "bk_1049",
    "title": "Stars Over Lagos",
    "author": "Chinedu Eze",
    "genre": "fantasy",
    "published_year": 2024,
    "isbn": "978-1-234567-89-7",
    "pages": 401,
    "average_rating": null,
    "created_at": "2026-12-08T09:30:00Z",
    "updated_at": "2026-12-08T09:30:00Z"
  }
}
```

**Possible Errors:** `400`, `401`, `409` (ISBN already exists), `422`

---

### Update a Book

Updates one or more fields of an existing book. Only send the fields you want to change.

```http
PATCH /books/{book_id}
```

**Example Request**

```bash
curl -X PATCH https://api.bookshelf.example.com/v1/books/bk_1049 \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "pages": 415 }'
```

**Example Response** — `200 OK`

```json
{
  "data": {
    "id": "bk_1049",
    "title": "Stars Over Lagos",
    "pages": 415,
    "updated_at": "2026-12-08T10:05:00Z"
  }
}
```

**Possible Errors:** `400`, `401`, `404`, `422`

---

### Delete a Book

Permanently deletes a book and all of its reviews.

```http
DELETE /books/{book_id}
```

**Example Request**

```bash
curl -X DELETE https://api.bookshelf.example.com/v1/books/bk_1049 \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response** — `204 No Content`

*(No response body.)*

**Possible Errors:** `401`, `403`, `404`

---

### List Reviews for a Book

```http
GET /books/{book_id}/reviews
```

**Example Response** — `200 OK`

```json
{
  "data": [
    {
      "id": "rv_501",
      "book_id": "bk_1001",
      "reviewer_name": "Tolu A.",
      "rating": 5,
      "comment": "Beautifully written and hard to put down.",
      "created_at": "2025-07-19T14:48:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total_items": 1,
    "total_pages": 1
  }
}
```

---

### Add a Review

```http
POST /books/{book_id}/reviews
```

**Request Body**

| Field           | Type    | Required | Description                       |
|-----------------|---------|----------|-----------------------------------|
| `reviewer_name` | string  | Yes      | Display name of the reviewer      |
| `rating`        | integer | Yes      | Whole number from `1` to `5`      |
| `comment`       | string  | No       | Review text (max 2,000 characters)|

**Example Request**

```bash
curl -X POST https://api.bookshelf.example.com/v1/books/bk_1001/reviews \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "reviewer_name": "Grace M.",
    "rating": 4,
    "comment": "Great pacing, slightly slow ending."
  }'
```

**Example Response** — `201 Created`

```json
{
  "data": {
    "id": "rv_502",
    "book_id": "bk_1001",
    "reviewer_name": "Grace M.",
    "rating": 4,
    "comment": "Great pacing, slightly slow ending.",
    "created_at": "2026-12-08T11:12:00Z"
  }
}
```

**Possible Errors:** `400`, `401`, `404`, `422`

---

## Data Models

### Book

| Field            | Type             | Description                              |
|------------------|------------------|------------------------------------------|
| `id`             | string           | Unique ID, prefixed with `bk_`           |
| `title`          | string           | Book title                               |
| `author`         | string           | Author's full name                       |
| `genre`          | string           | Book genre                               |
| `published_year` | integer \| null  | Year of publication                      |
| `isbn`           | string \| null   | ISBN-13                                  |
| `pages`          | integer \| null  | Page count                               |
| `average_rating` | number \| null   | Average of all review ratings (1.0–5.0)  |
| `created_at`     | string (ISO 8601)| When the record was created              |
| `updated_at`     | string (ISO 8601)| When the record was last updated         |

### Review

| Field           | Type              | Description                          |
|-----------------|-------------------|--------------------------------------|
| `id`            | string            | Unique ID, prefixed with `rv_`       |
| `book_id`       | string            | ID of the reviewed book              |
| `reviewer_name` | string            | Reviewer's display name              |
| `rating`        | integer           | Rating from 1 to 5                   |
| `comment`       | string \| null    | Review text                          |
| `created_at`    | string (ISO 8601) | When the review was posted           |

---

## Error Handling

Errors follow a consistent format:

```json
{
  "error": {
    "code": "validation_error",
    "message": "The 'rating' field must be between 1 and 5.",
    "field": "rating"
  }
}
```

| Status | Code                   | Meaning                                         |
|--------|------------------------|-------------------------------------------------|
| `400`  | `bad_request`          | Malformed JSON or invalid query parameter       |
| `401`  | `unauthorized`         | Missing or invalid API key                      |
| `403`  | `forbidden`            | Your key lacks permission for this action       |
| `404`  | `not_found`            | The requested resource does not exist           |
| `409`  | `conflict`             | Resource already exists (e.g. duplicate ISBN)   |
| `422`  | `validation_error`     | A field failed validation                       |
| `429`  | `rate_limit_exceeded`  | Too many requests, so wait and retry            |
| `500`  | `internal_error`       | Something went wrong on our side                |

---

## Changelog

| Version | Date       | Changes                                   |
|---------|------------|-------------------------------------------|
| 1.0.0   | 2026-12-08 | Initial release: Books and Reviews endpoints |