# Chapter 028: Upload and Validate Files

## Use multipart file input

A client uploads a file using `multipart/form-data`. FastAPI provides `UploadFile`, a file-like object suited to uploads, and `File` to declare the input:

```python
from typing import Annotated
from fastapi import FastAPI, File, UploadFile

app = FastAPI()

@app.post("/uploads")
async def upload_file(file: Annotated[UploadFile, File()]):
    first_bytes = await file.read(100)
    await file.close()
    return {
        "filename": file.filename,
        "content_type": file.content_type,
        "sample_size": len(first_bytes),
    }
```

`UploadFile` exposes a filename, a reported content type, and asynchronous file operations. The file may be stored in a temporary file rather than loaded completely into memory. `await file.read(100)` reads up to 100 bytes. For a very large file, process it in chunks rather than calling `read()` for the whole file.

The server requires multipart parsing support. It is commonly installed with FastAPI's standard extras. A request can include both form fields and files when its contract requires both.

## Validate uploads defensively

Treat filename and content type as untrusted client claims. A user can rename a file or send a false MIME value. For sensitive processing, check allowed extensions, inspect file signatures or parse the content safely, enforce a size limit, and scan where required. Store uploads under a server-generated name rather than trusting a path supplied by the client. Never build a filesystem path directly from an unchecked filename.

Limit request sizes at the server, proxy, or application boundary. A small application-level check after a complete read may be too late because the server has already accepted the data. For streaming checks, count bytes as chunks arrive and abort when the configured limit is exceeded.

## Save only after choosing a safe policy

A production upload flow should define allowed formats, maximum size, storage location, access permissions, retention, malware scanning needs, and cleanup for abandoned files. The original filename can be stored as display metadata, but it should not determine the storage path. Avoid serving arbitrary uploaded files as trusted HTML or executable content.

## Exercises with solutions

### Exercise 1: Choose the upload type

Which FastAPI type provides a file-like interface for an uploaded file?

**Solution:** `UploadFile`.

### Exercise 2: Is the MIME type proof?

Can the server trust `file.content_type` as proof that the file contains that format?

**Solution:** No. It is provided by the client and can be inaccurate or malicious.

### Exercise 3: Protect storage paths

Why should a server avoid joining an unchecked client filename directly to an upload directory?

**Solution:** A crafted filename could include path components and attempt to write outside the intended directory. Generate a safe server-side storage name and validate inputs.

## Coding challenge: Count an uploaded file safely

Read an upload in chunks and stop if it exceeds a small demonstration limit:

```python
from typing import Annotated
from fastapi import FastAPI, File, HTTPException, UploadFile

app = FastAPI()
MAX_BYTES = 1_000_000

@app.post("/uploads/inspect")
async def inspect_upload(file: Annotated[UploadFile, File()]):
    total = 0
    try:
        while chunk := await file.read(64 * 1024):
            total += len(chunk)
            if total > MAX_BYTES:
                raise HTTPException(status_code=413, detail="File is too large")
    finally:
        await file.close()
    return {"filename": file.filename, "size_bytes": total}
```

**Expected behavior:** files up to 1,000,000 bytes return their observed size; a larger upload produces `413 Payload Too Large`. In production, also enforce limits before the application buffers excessive request data, validate content, and use safe storage. This sample counts bytes but does not save the file.

## Recap

Declare uploads with `UploadFile` and `File`, process large files in chunks, and treat filename and content type as untrusted. Enforce limits, inspect content safely, and never use unchecked client filenames as storage paths. Next, learn to return files and other custom response types.

## References

- [Request files](https://fastapi.tiangolo.com/tutorial/request-files/)
