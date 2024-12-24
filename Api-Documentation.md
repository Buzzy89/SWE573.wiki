# API Documentation

## Authentication Endpoints

### Register User
```http
POST /api/auth/register
```

**Request Body:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "token": "string",
  "user": {
    "id": "number",
    "username": "string",
    "email": "string"
  }
}
```

### Login
```http
POST /api/auth/login
```

**Request Body:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "token": "string",
  "user": {
    "id": "number",
    "username": "string",
    "email": "string"
  }
}
```

## Posts Endpoints

### Get All Posts
```http
GET /api/posts/main
```

**Query Parameters:**
- page (optional): number
- size (optional): number

**Response:**
```json
{
  "content": [
    {
      "id": "number",
      "title": "string",
      "description": "string",
      "mediaUrl": "string",
      "userId": "number",
      "user": {
        "id": "number",
        "username": "string"
      },
      "tags": ["string"],
      "createdAt": "string",
      "updatedAt": "string"
    }
  ],
  "totalPages": "number",
  "totalElements": "number",
  "last": "boolean",
  "size": "number",
  "number": "number"
}
```

### Create Post
```http
POST /api/posts/create
```

**Request Body (multipart/form-data):**
```
title: string
description: string
media: file
userId: number
shapes: string[]
colors: string[]
materials: string[]
wikiDataLabels: {
  qid: string
  title: string
  description: string
}[]
weight: number
height: number
width: number
depth: number
tags: string[]
```

### Get Post by ID
```http
GET /api/posts/{id}
```

**Response:**
```json
{
  "id": "number",
  "title": "string",
  "description": "string",
  "mediaUrl": "string",
  "userId": "number",
  "user": {
    "id": "number",
    "username": "string"
  },
  "tags": ["string"],
  "shapes": ["string"],
  "colors": ["string"],
  "materials": ["string"],
  "wikiDataLabels": [
    {
      "qid": "string",
      "title": "string",
      "description": "string"
    }
  ],
  "weight": "number",
  "height": "number",
  "width": "number",
  "depth": "number",
  "createdAt": "string",
  "updatedAt": "string"
}
```

## Comments Endpoints

### Get Comments by Post
```http
GET /api/comments/post/{postId}
```

**Response:**
```json
[
  {
    "id": "number",
    "content": "string",
    "userId": "number",
    "postId": "number",
    "user": {
      "id": "number",
      "username": "string"
    },
    "createdAt": "string",
    "updatedAt": "string"
  }
]
```

### Create Comment
```http
POST /api/comments/create
```

**Request Body:**
```json
{
  "content": "string",
  "postId": "number",
  "userId": "number",
  "parentId": "number (optional)"
}
``` 