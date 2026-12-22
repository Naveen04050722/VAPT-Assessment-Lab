# FTP and IIS Security Review

## 1. Overview

The Windows 7 Ultimate SP1 Client02 system was assessed for FTP and IIS security weaknesses.

**Target:** Windows 7 Ultimate SP1 Client02  
**FTP Service:** Microsoft FTP Service  
**Web Server:** Microsoft IIS 7.5

## 2. Anonymous FTP Access

Anonymous FTP access was identified on Client02.

During validation, anonymous access permitted:

- Reading directory contents and files.
- Uploading files.
- Deleting files.

### Security impact

Unrestricted anonymous FTP access can expose sensitive information and allow unauthorized file modifications.

Where the FTP upload directory is connected to the IIS web root, uploaded files may also become accessible through the web server.

### Recommendations

- Disable anonymous FTP access unless explicitly required.
- Restrict FTP permissions using least privilege.
- Separate FTP upload directories from web server directories.
- Restrict write and delete permissions.
- Monitor FTP access and file changes.

## 3. FTP-to-IIS Exposure

The assessment identified that the FTP upload location mapped to the IIS web root.

Uploaded content was accessible through IIS. This demonstrates a security risk when users can upload files into a directory served by a web server.

### Security impact

An attacker with upload access may be able to publish unauthorized content or expose the application to additional risks.

### Recommendations

- Store uploaded files outside the web root.
- Validate file extensions and content.
- Prevent execution of uploaded scripts.
- Apply appropriate file-system permissions.
- Monitor web directories for unauthorized changes.

## 4. ASP.NET Web Shell Source Review

A file named `cmdasp.aspx` was identified during the assessment.

Its source code was inspected statically. The file appeared to contain ASP.NET command-shell functionality.

**Validation limitation:** The file was not executed. No successful command execution or remote compromise is claimed.

### Recommendations

- Remove unauthorized or unnecessary web-shell files.
- Review IIS application directories for suspicious scripts.
- Restrict write permissions on web application directories.
- Monitor file creation and modification events.

## 5. Conclusion

The assessment identified significant FTP access-control weaknesses and an FTP-to-IIS directory exposure. Anonymous access and writable web directories should be disabled or restricted, followed by a controlled retest.
