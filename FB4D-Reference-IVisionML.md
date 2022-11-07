### Interface _IVisionML_ 

This interface provides two functions for image analysis based on the _Cloud Vision API_. While the methode _AnnotateFile_ expects the image file in TIF or GIF format in Base64 notation as first parameter, the second methode _AnnotateStorage_ expects an object reference in the storage to an image file in the same formats. In addition to image analyse, the same two methods are able to anaylse documents in the PDF format.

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

In the parameter _ContentType_, the file type is passed as an HTTP standardized value ('image/gif', 'image/tiff', or 'application/pdf'). 

The parameter _Features_ contains a set of the following features to process the image or the document: 

    TVisionMLFeature = (vmlUnspecific, vmlFaceDetection, vmlLandmarkDetection,
      vmlLogoDetection, vmlLabelDetection, vmlTextDetection, vmlDocTextDetection,
      vmlSafeSearchDetection, vmlImageProperties, vmlCropHints, vmlWebDetection,
      vmlProductSearch, vmlObjectLocalization);

The optional parameter _MaxResultsPerFeature_ limits the number of results for each selected feature. 

The optional parameter _Model_ allow to choose between the official (stable) model or the latest beta model version.

As result both methods returns an object that provides the interface _IVisionMLResponse_:

    IVisionMLResponse = interface(IInterface)
      function GetFormatedJSON: string;
      function GetNoPages: integer;
      function GetPageAsFormatedJSON(PageNo: integer = 0): string;
      function GetError(PageNo: integer = 0): TErrorStatus;
      function LabelAnnotations(PageNo: integer = 0): TAnnotationList;
      function LandmarkAnnotations(PageNo: integer = 0): TAnnotationList;
      function LogoAnnotations(PageNo: integer = 0): TAnnotationList;
      function TextAnnotations(PageNo: integer = 0): TAnnotationList;
      function FullTextAnnotations(PageNo: integer = 0): TTextAnnotation;
      function ImagePropAnnotation(
        PageNo: integer = 0): TImagePropertiesAnnotation;
      function CropHintsAnnotation(PageNo: integer = 0): TCropHintsAnnotation;
      function WebDetection(PageNo: integer = 0): TWebDetection;
      function SafeSearchAnnotation(PageNo: integer = 0): TSafeSearchAnnotation;
      function FaceAnnotation(PageNo: integer = 0): TFaceAnnotationList;
      function LocalizedObjectAnnotation(
        PageNo: integer = 0): TLocalizedObjectList;
      function ProductSearchAnnotation(
        PageNo: integer = 0): TProductSearchAnnotation;
      function ImageAnnotationContext(
        PageNo: integer = 0): TImageAnnotationContext;
    end; 

The first getter method _GetFormatedJSON_ returns the JSON Object returned from the Vision API in its original form. Since this JSON has a high nesting depth and the interpretation is complex, the _IVisionMLResponse_ interface provides easy-to-use getter methods with records for all data structures returned by VisionML. 