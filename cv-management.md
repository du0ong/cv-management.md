# CV Management - Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant CVManagementPage
    participant CVController
    participant CVService
    participant CVRepository
    participant MySQL

    %% Create CV
    Note over User,MySQL: Create New CV
    User->>CVManagementPage: Enter CV information
    CVManagementPage->>CVController: POST /api/cv/create
    CVController->>CVService: createCV(cvData)
    
    alt Validation Success
        CVService->>CVRepository: save(cvData)
        CVRepository->>MySQL: INSERT INTO cv
        MySQL-->>CVRepository: success
        CVRepository-->>CVService: cvSaved
        CVService-->>CVController: cvData
        CVController-->>CVManagementPage: HTTP 201
        CVManagementPage-->>User: Display new CV
    else Validation Failed
        CVService-->>CVController: Error: Invalid data
        CVController-->>CVManagementPage: HTTP 400
        CVManagementPage-->>User: Display error message
    end

    %% Update CV
    Note over User,MySQL: Update CV
    User->>CVManagementPage: Select CV + edit
    CVManagementPage->>CVController: PUT /api/cv/{id}
    CVController->>CVService: updateCV(id, cvData)
    
    alt CV Exists and Valid
        CVService->>CVRepository: update(id, cvData)
        CVRepository->>MySQL: UPDATE cv SET ...
        MySQL-->>CVRepository: success
        CVRepository-->>CVService: updated
        CVService-->>CVController: cvData
        CVController-->>CVManagementPage: HTTP 200
        CVManagementPage-->>User: Display success message
    else CV Not Found
        CVService-->>CVController: Error: CV not found
        CVController-->>CVManagementPage: HTTP 404
        CVManagementPage-->>User: Display "CV not found"
    end

    %% Upload CV
    Note over User,MySQL: Upload CV File
    User->>CVManagementPage: Select CV file (PDF/DOCX)
    CVManagementPage->>CVController: POST /api/cv/upload
    CVController->>CVService: uploadCV(file)
    
    alt File Format Valid
        CVService->>CVRepository: saveFile(fileUrl)
        CVRepository->>MySQL: INSERT INTO cv_file ...
        MySQL-->>CVRepository: success
        CVRepository-->>CVService: fileSaved
        CVService-->>CVController: fileUrl
        CVController-->>CVManagementPage: HTTP 200
        CVManagementPage-->>User: Display uploaded file
    else Invalid File Format
        CVService-->>CVController: Error: Invalid format
        CVController-->>CVManagementPage: HTTP 400
        CVManagementPage-->>User: Display "Only PDF/DOCX allowed"
    end

    %% Set Default CV
    Note over User,MySQL: Set Default CV
    User->>CVManagementPage: Click "Set as Default"
    CVManagementPage->>CVController: PUT /api/cv/{id}/default
    CVController->>CVService: setDefaultCV(id)
    
    alt CV Exists
        CVService->>CVRepository: updateDefault(id)
        CVRepository->>MySQL: UPDATE cv SET is_default = ...
        MySQL-->>CVRepository: success
        CVRepository-->>CVService: updated
        CVService-->>CVController: success
        CVController-->>CVManagementPage: HTTP 200
        CVManagementPage-->>User: Display default badge
    else CV Not Found
        CVService-->>CVController: Error: CV not found
        CVController-->>CVManagementPage: HTTP 404
        CVManagementPage-->>User: Display "CV not found"
    end
```
