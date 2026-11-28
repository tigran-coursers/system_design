# Module 03: Image Upload

## What you will learn

- Where a system stores large files, such as images.
- What metadata is and why we store it separately.

## Simple explanation

Databases are good at small, structured data, such as names and dates. Images are large. If you put many images in a database, it becomes slow and backups take a long time. So systems usually keep files in object storage. They keep information about each file in the database.

Example: Sara uploads a photo of her cake. The server saves the photo in object storage with a key, such as `recipes/77/cake.jpg`. Then the server saves a row in the database. The row has the key, the owner, the size, and the file type. Later, a visitor opens the recipe. The server reads the row, finds the key, and gets the photo from object storage.

## Key terms

- **Object storage:** a service that stores files as objects, for example Amazon S3 or MinIO. It is cheap for large files.
- **Object key:** the unique name of a file in object storage.
- **Metadata:** data about a file, such as owner, size, type, and upload time.
- **Upload:** sending a file from the client to the system.
- **Download:** getting a file from the system to the client.

## Hints

- Draw upload and download on separate pages.
- The database stores the object key, not the image itself.
- Think about the order of steps. What happens if one step fails?

Next: [TASK.md](TASK.md)
