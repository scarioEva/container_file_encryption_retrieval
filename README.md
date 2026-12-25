# Container-Based File Encryption and Retrieval

A scalable file storage system that splits files into chunks, encrypts each chunk with AES, and distributes the encrypted chunks across Docker containers — then retrieves, decrypts and reassembles them on demand.

Built as coursework for **SOFT40051 – Advanced Software Engineering (2023/24)** at Nottingham Trent University by Akhil Ashokan (N1202438).

## How it works

1. **Create** — A file is written to a temporary folder and given a random generated name, so two files with the same name never overwrite each other.
2. **Split** — The file is split into fixed-size chunks (`fileName.txtpart0`, `fileName.txtpart1`, …) in the temp folder.
3. **Encrypt** — Each chunk is zipped and AES-encrypted. A random encryption key is generated per file and stored with the file ID in the encryption table, so the same file always uses the same key.
4. **Distribute** — The encrypted chunks are uploaded over SFTP to individual storage containers — one chunk per container.
5. **Retrieve** — The chunks are downloaded from the containers, decrypted with the stored key, and merged back into the original file.

## Features

- **User management** — Registration, login and logout, with separate admin and user logins. Admins see the user list; regular users see their own files. Profile editing and password changes included.
- **Database integration** — SQLite stores user profiles, file metadata, access control lists (ACLs), encryption keys, file logs and file versions.
- **File management** — Create, update and delete files. Updating a file creates a new version (e.g. `file2part0.zip`) and increments the version number instead of overwriting.
- **Encryption / decryption** — AES encryption of every chunk before distribution, and decryption on retrieval using the key stored against the file ID.
- **File storage** — Encrypted chunks are stored across four Docker containers, one chunk per container, uploaded via SFTP.
- **Permissions** — Files can be shared with other users. Reading is the default permission; write access can be granted, updated or revoked, all controlled through the ACL table.
- **File chunking** — Files are split into fixed-size chunks for storage and merged back together after decryption on retrieval.
- **Audit trail** — Every action (create, update, delete, permission change, restore, rollback) is logged in the `FileLogs` table, viewable by the file owner.
- **Backup and recovery** — Deleted files are soft-deleted (marked inactive with a deletion date) and can be restored within 31 days. After 31 days the file, its versions, ACL entries, logs and encryption keys are permanently removed. Any version can be rolled back to.
- **File metadata** — File name, size, owner, creation date and modification history are stored in SQLite.
- **Scalability** — More storage containers can be added with Docker Compose to handle increased demand.

## Tech stack

| Technology | Use |
|---|---|
| Java 11 | Application language |
| JavaFX 13 (FXML) | Desktop user interface |
| SQLite (sqlite-jdbc 3.40.0.0) | User profiles, file metadata, ACLs, encryption keys, logs, versions |
| JSch 0.1.55 | SFTP transfers to the storage containers |
| zip4j 2.6.1 | AES-encrypted zip archives for file chunks |
| Maven | Build and dependency management |
| Docker / Docker Compose | Storage containers |

## Project structure

- `src/` — Java source, including the controllers (`MainController`, `PrimaryController`, `FileController`, `RegisterController`, `EditProfileController`, `ChangepassController`, `FileRestoreController`, `LogsController`), `DB.java` (database access), `FileManagement.java`, `FileChunk.java` (split/merge, encryption) and `FileServers.java` (container uploads)
- `pom.xml` — Maven build, JavaFX plugin and dependencies
- `dependency-reduced-pom.xml` — Shaded build output

## Getting started

### Prerequisites

- JDK 11
- Maven
- Docker and Docker Compose for the storage containers

### Configuration

The application expects its working directory at `/home/ntu-user/App`:

- Local temp folder: `/home/ntu-user/App/temp/`
- Remote container directory: `/home/ntu-user/App/`
- SQLite database: `jdbc:sqlite:/home/ntu-user/App/comp20081.db`

Container IP addresses are defined in `FileServers.java`.

### Run

```bash
mvn clean javafx:run
```

## Coursework note

This project was developed for the Advanced Software Engineering module (SOFT40051) at Nottingham Trent University, targeting the Distinction criteria: files split into chunks, each chunk encrypted, and each container storing an encrypted chunk.

## Copyright and Licence

Copyright (c) 2024 Akhil Ashokan. All rights reserved. Shared for
portfolio viewing only. No copying, reuse, redistribution, or submission
as coursework without written permission. See the [LICENSE](LICENSE) file.
