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

#### Label Annotation List

The method _IVisionMLResponse.LabelAnnotations_ returns a list of labels when the feature _vmlLabelDetection_ was selected for _Annotate_.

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

The methode _AddStrings_ can be used to 
All other values of _TEntityAnnotation_ are empty for label detection and are used for other features.

#### Localized Object Annotation List

The Vision API can detect and extract multiple objects in an image. For this purpose use the feature _vmlObjectLocalization_ and call the method _IVisionMLResponse.LocalizedObjectAnnotation_ to receive a list of the following records:

    TLocalizedObjectAnnotation = record
      Id: string;
      LanguageCode: string;
      Name: string;
      Score: double;
      BoundingPoly: TBoundingPoly;
      procedure AddStrings(s: TStrings; Indent: integer);
    end;

Object localization identifies multiple objects in an image and provides localized object annotations for each object in the image. 
Each _LocalizedObjectAnnotation_ identifies information about the object, the position of the object, and rectangular bounds for the region of the image that contains the object.

The _Name_ describes the object in english. The _Id_ contains a machine-generated identifier (MID) corresponding to the entity's Google Knowledge Graph entry.

    TVertex = record
      x: integer;
      y: integer;
    end;

    TNormalizedVertex = record
      x: double;
      y: double;
    end;  

    TBoundingPoly = record  
      Vertices: array of TVertex;
      NormalizedVertices: array of TNormalizedVertex;
    end;

The _BoundingPoly_ contains for this call normalized vertices only. Therefore, the coordinates are normalized (0..1) to the width and height of the image.

#### Full Text Annotation List

The Vision API can detect and extract text from images. There are two annotation features that support optical character recognition (OCR):
* The feature _vmlTextDetection_ detects and extracts text from any image. For example, a photograph might contain a street sign or traffic sign. The JSON includes the entire extracted string, as well as individual words, and their bounding boxes.
* The feature _vmlDocTextDetection_ also extracts text from an image, but the response is optimized for dense text and documents. 

Text analysis divides the text in four levels: Blocks, Paragraph, Word and Symbol (single character or glyph).

For both features, only the method `function IVisionMLResponse.FullTextAnnotations(PageNo: integer = 0): TTextAnnotation;` delivers result. 
During the development of the FB4D wrapper, the cloud never returned any results in `function IVisionMLResponse.TextAnnotations(PageNo: integer = 0): TAnnotationList`.
With the function _vmlDocTextDetection_ in comparison to _vmlTextDetection_ more information is returned within the structure _TTextAnnotation_. So the confidence values are returned down to the level of the symbol.

    TTextAnnotation = record
      Text: string;
      EncodedText: string;
      TextPages: array of TTextPages;
      function GetText(MinConfidence: double): string;
    end;

The record _TTextAnnotation_ essentially contains an array for the pages _TTextPages_. Beside this the whole detected text is returned by ML Vision, where FB4D provides it in the original version _Text_ and in the encoded version _EncodedText_. Additionally, TTextAnnotation.GetText(MinConfidence: double) allows you to recursively search for all texts that contain a confidence value greater than or equal to the passed minimum value.

    TTextPages = record
      TextProperty: TTextProperty;
      Width, Height: integer;
      Blocks: array of TBlock;
      Confidence: double;
    end;

The record _TTextPages_ essentially contains an array for text blocks _TBlock_. Beside of this it returns width and height for PDF only. _TextProperty_ contains information about the detected language and their confidence walue. The helper function `TFirebaseHelpers.GetLanguageInEnglishFromCode` converts the LanguageCode into the english name of the language. See this docuement which language is supported: (cloud.google.com/vision/docs/languages)[https://cloud.google.com/vision/docs/languages].

    TTextProperty = record
      DetectedLanguages: array of TDetectedLanguage;
      DetectedBreakType: TDetectedBreakType;
      DetectedBreakIsPrefix: boolean;
    end;

    TDetectedLanguage = record
      LanguageCode: string;
      Confidence: double;
    end;

    TDetectedBreakType = (dbtUnknown, dbtSpace, dbtSureSpace, dbtEOLSureSpace, dtbHyphen, dbtLineBreak);

The _DetectedBreakType_ informs about the type of block separation:

* EolSureSpace: Line-wrapping break.
* Hyphen: End-line hyphen that is not present in text; does not co-occur with SPACE, LEADER_SPACE, or LINE_BREAK.
* LineBreak: Line break that ends a paragraph.
* Space: Regular space.
* SureSpace: Sure space (very wide).
* Unknown: Unknown break label type.

The _BlockType_ informs about the detected block kind.

    TBlockType = (btUnkown, btText, btTable, btPicture, btRuler, btBarcode);

* Barcode: Barcode block.
* Picture: Image block.
* Ruler: Horizontal/vertical line box.
* Table: Table block.
* Text: Regular text block.
* Unknown: Unknown block type.

The record _TBlock_ essentially contains an array for text blocks _TParagraph_.

    TBlock = record
      TextProperty: TTextProperty;
      BoundingBox: TBoundingPoly;
      Paragraphs: array of TParagraph;
      BlockType: TBlockType;
      Confidence: double;
    end;

The record _TParagraph_ essentially contains an array for text blocks _TWord_.

    TParagraph = record
      TextProperty: TTextProperty;
      BoundingBox: TBoundingPoly;
      Words: array of TWord;
      Confidence: double;
    end;

The record _TWord_ essentially contains an array for text blocks _TSymbols_.

    TWord = record
      TextProperty: TTextProperty;
      BoundingBox: TBoundingPoly;
      Symbols: array of TSymbols;
      Confidence: double;
    end;

The record _TSymbols_ corresponds to the bottom level of text analysis. The character/glyph is stored in the _Text_ as string.

    TSymbols = record
      TextProperty: TTextProperty;
      BoundingBox: TBoundingPoly;
      Text: string;
      Confidence: double;
    end;

#### Landmark Annotation List

With the feature _vmlLandmarkDetection_ the VisionML detects popular natural and human-made structures within an image.

The `function IVisionMLResponse.LandmarkAnnotations(PageNo: integer = 0): TAnnotationList` returns a list of landmarks wheres in the resulting record _TEntityAnnotation_ the variable _Locations_ contains an array of _TLocationInfo_:

    TLocationInfo = record
      Latitude, Longitude: Extended;
    end;

#### Logo Annotation List

With the feature _vmlLogoDetection_ the VisionML detects popular logos of widely used brands. 

The function `IVisionMLResponse.LogoAnnotations` returns a list of _TEntityAnnotation_

#### Face Annotation List

With the feature _vmlFaceDetection_ The VisionML recognizes all faces of persons in the image. 
Thereby the faces are measured and simple emotions are checked. It is important to note that this function does not yet enable the identification of persons. It also does not return estimated values about age and gender.

The function `IVisionMLResponse.FaceAnnotation` returns a list of _TFaceAnnotation_.

    TFaceAnnotation = record
      BoundingPoly: TBoundingPoly;
      FaceDetectionBP: TBoundingPoly;
      FaceLandmarks: array of TFaceLandmark;
      RollAngle: double; // -180..180
      PanAngle: double; // -180..180
      TiltAngle: double; // -180..180
      DetectionConfidence: double; // 0..1
      LandmarkingConfidence: double; // 0..1
      JoyLikelihood: TLikelihood; 
      SorrowLikelihood: TLikelihood;
      AngerLikelihood: TLikelihood;
      SurpriseLikelihood: TLikelihood;
      UnderExposedLikelihood: TLikelihood;
      BlurredLikelihood: TLikelihood;
      HeadwearLikelihood: TLikelihood;
    end;

    TLikelihood = (lhUnknown, lhVeryUnlikely, lhUnlikely, lhPossible, lhLikely, lhVeryLikely);

    TFaceLandmark = record
      FaceLandmarkType: TFaceLandmarkType;
      Position: TFacePosition;
    end;

    TFaceLandmarkType = (flmUnkown, flmLeftEye, flmRightEye,
      flmLeftOfLeftEyeBrow, flmRightOfLeftEyeBrow,
      flmLeftOfRightEyeBrow, flmRightOfRightEyeBrow,
      flmMidpointBetweenEyes, flmNoseTip, flmUpperLip, flmLowerLip,
      flmMouthLeft, flmMouthRight, flmMouthCenter,
      flmNoseBottomRight, flmNoseBottomLeft, flmNoseBottomCenter,
      flmLeftEyeTopBoundary, flmLeftEyeRightCorner,
      flmLeftEyeBottomBoundary, flmLeftEyeLeftCorner,
      flmRightEyeTopBoundary, flmRightEyeRightCorner,
      flmRightEyeBottomBoundary, flmRightEyeLeftCorner,
      flmLeftEyebrowUpperMidpoint, flmRightEyebrowUpperMidpoint,
      flmLeftEarTragion, flmRightEarTragion,
      flmLeftEyePupil, flmRightEyePupil,
      flmForeheadGlabella, flmChinGnathion,
      flmChinLeftGonion, flmChinRightGonion,
      flmLeftCheekCenter, flmRightCheekCenter);

#### Web Detection

    TWebDetection = record
      WebEntities: array of TWebEntity;
      FullMatchingImages: array of TWebImage;
      PartialMatchingImages: array of TWebImage;
      PagesWithMatchingImages: array of TWebPage;
      VisuallySimilarImages: array of TWebImage;
      BestGuessLabels: array of TWebLabel;
    end;

    TWebPage = record
      URL: string;
      Score: Double;
      PageTitle: string;
      FullMatchingImages: array of TWebImage;
      PartialMatchingImages: array of TWebImage;
    end;

    TWebLabel = record
      LabelText: string;
      LanguageCode: string;
    end;

    TWebImage = record
      URL: string;
      Score: Double;
    end;

#### Safe Search Annotation  

    TSafeSearchAnnotation = record
      AdultContent: TLikelihood;
      Spoof: TLikelihood;
      MedicalImage: TLikelihood;
      ViolentContent: TLikelihood;
      RacyContent: TLikelihood;
    end;

#### Product Search Annotation

    TProductSearchAnnotation = record
      IndexTime: TDateTime;
      ProductResults: array of TProductResult;
      GroupedProductResults: array of TGroupedProductResult;
    end;

    TProductResult = record
      Product: TProduct;
      Score: double;
      Image: string;
    end;

    TKeyValue = record
      Key: string;
      Value: string;
    end;

    TProduct = record
      Name: string;
      DisplayName: string;
      Description: string;
      ProductCategory: string;
      ProductLabels: array of TKeyValue;
    end;

    TGroupedProductResult = record
      BoundingPoly: TBoundingPoly;
      ProductResults: array of TProductResult;
      ObjectAnnotations: array of TObjectAnnotation;
    end;

    TObjectAnnotation = record
      Id: string;
      LanguageCode: string;
      Name: string;
      Score: double;
    end;

#### Image Annotation Context

    TImageAnnotationContext = record
      URI: string;
      PageNumber: integer;
    end;

#### Image Prop Annotation

    TImagePropertiesAnnotation = record
      DominantColors: array of TColorInfo;
    end;

#### Crop Hints Annotation

    TCropHintsAnnotation = record
      CropHints: array of TCropHints; 
    end;

    TCropHint = record
      BoundingPoly: TBoundingPoly;
      Confidence: double;
      ImportanceFraction: double;
    end;
 