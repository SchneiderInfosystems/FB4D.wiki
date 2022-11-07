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

For PDF documents which, unlike an image, may contain more than one page, the _GetNoPages_ function returns the number of pages. In all getter methods for feature-specific results the number of pages for analyzed PDF documents must be specified in the range between 0 and NoPages - 1. 

The method _LabelAnnotations_ returns a list of labels when the feature _vmlLabelDetection_ was selected for _Annotate_.

    TEntityAnnotation = record
      Id: string;
      Locale: string;
      Description: string;
      Score, Topicality, Confidence: double;
      BoundingBox: TBoundingPoly;
      Locations: array of TLocationInfo;
      Properties: array of TProperty;
      procedure AddStrings(s: TStrings; Indent: integer);
    end;

    TAnnotationList = array of TEntityAnnotation;  end;

The _Id_ string can contain a machine-generated identifier (MID) corresponding to the entity's Google Knowledge Graph entry. Note that mid values remain unique across different languages, so you can use these values to tie entities together from different languages. To inspect MID values, refer to the [Google Knowledge Graph API](https://developers.google.com/knowledge-graph/reference/rest/v1/) documentation.

The _Description_ string contains a description of the assoicated label in English.

The _Score_ number is used for the confidence value, which ranges from 0 (no confidence) to 1 (very high confidence). This number is a measure of the detection quality. In simple terms, this value means how sure the machine learning engine is that this label is correct.

The _Topicality_ value is a measure for the relevancy of the label within the entire image. It measures how important or how central a label is to the overall context of a page.

All other values of _TEntityAnnotation_ are empty for label detection and are used for other features. 