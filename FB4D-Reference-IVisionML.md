### Interface _IVisionML_ 

This interface provides two functions for image analysis based on the _Cloud Vision API_. While the methode _AnnotateFile_ expects the image file in TIF or GIF format in Base64 notation as first parameter, the second methode _AnnotateStorage_ expects an object reference in the storage to an image file in the same formats.  

    IVisionML = interface(IInterface)
      function AnnotateFileSynchronous(const FileAsBase64,
        ContentType: string; Features: TVisionMLFeatures;
        MaxResultsPerFeature: integer = 50;
        Model: TVisionModel = vmStable): IVisionMLResponse;
      procedure AnnotateFile(const FileAsBase64,
        ContentType: string; Features: TVisionMLFeatures;
        OnAnnotate: TOnAnnotate; OnAnnotateError: TOnRequestError;
        const RequestID: string = ''; MaxResultsPerFeature: integer = 50;
        Model: TVisionModel = vmStable);

      function AnnotateStorageSynchronous(const RefStorageCloudURI,
        ContentType: string; Features: TVisionMLFeatures;
        MaxResultsPerFeature: integer = 50;
        Model: TVisionModel = vmStable): IVisionMLResponse;
      procedure AnnotateStorage(const RefStorageCloudURI,
        ContentType: string; Features: TVisionMLFeatures;
        OnAnnotate: TOnAnnotate; OnAnnotateError: TOnRequestError;
        MaxResultsPerFeature: integer = 50;
        Model: TVisionModel = vmStable);
    end;