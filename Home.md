# Types

  - [Stem](/Stem)
  - [StemValue](/StemValue)
  - [CTFontSpecifierConstants](/CTFontSpecifierConstants)
  - [Device.WIFI](/Device_WIFI)
  - [Device.CPU](/Device_CPU)
  - [Device.DiskSpace](/Device_DiskSpace)
  - [Device.MemorySpace](/Device_MemorySpace)
  - [Device](/Device)
  - [Device.\`Type\`](/Device_%60Type%60)
  - [Device.Version](/Device_Version)
  - [Gcd](/Gcd)
  - [Notice](/Notice)
  - [NoticeTokens](/NoticeTokens)
  - [NoticeType](/NoticeType)
  - [NoticeType.Void](/NoticeType_Void)
  - [OrderedSet](/OrderedSet):
    https://github.com/Weebly/OrderedSet/blob/master/Sources/OrderedSet.swift
  - [DiskFileStorage](/DiskFileStorage)
  - [DiskFileStorage.File](/DiskFileStorage_File)
  - [DiskFileStorage.PathType](/DiskFileStorage_PathType)
  - [MemoryStrorage](/MemoryStrorage)
  - [Strorage](/Strorage)
  - [RegexPattern](/RegexPattern)
  - [Regex](/Regex)
  - [FilePath](/FilePath)
  - [FilePath.FilePathError](/FilePath_FilePathError)
  - [FilePath.\`Type\`](/FilePath_%60Type%60)
  - [FilePath.Attributes](/FilePath_Attributes)
  - [SwiftyJSONError](/SwiftyJSONError)
  - [Type](/Type):
    JSON's type definitions.
  - [JSON](/JSON)
  - [Index](/Index)
  - [JSONKey](/JSONKey)
  - [writingOptionsKeys](/writingOptionsKeys)
  - [Delegate](/Delegate)
  - [WeakBox](/WeakBox)
  - [Data.MimeType](/Data_MimeType)
  - [OBJC](/OBJC)
  - [OBJC.Encode](/OBJC_Encode)
  - [OBJC.Protocol2](/OBJC_Protocol2)
  - [OBJC.Property](/OBJC_Property)
  - [OBJC.Method](/OBJC_Method)
  - [OBJC.Object](/OBJC_Object):
    实例
  - [OBJC.Class](/OBJC_Class):
    类型
  - [RunTime](/RunTime)
  - [RunTime.MethodKind](/RunTime_MethodKind)
  - [RunTime.Print](/RunTime_Print)
  - [UIApplication.Info](/UIApplication_Info)
  - [UIApplication.Path](/UIApplication_Path)
  - [UIApplication.OpenURLType](/UIApplication_OpenURLType)
  - [NSAttributedString.Attribute](/NSAttributedString_Attribute):
    富文本属性
  - [NSAttributedString.VerticalGlyphFormStyle](/NSAttributedString_VerticalGlyphFormStyle):
    文字排版方向
  - [NSAttributedString.AttributeLigatureType](/NSAttributedString_AttributeLigatureType):
    连字符
  - [UIColorHexBox](/UIColorHexBox)
  - [STGestureRecognizer](/STGestureRecognizer)
  - [TapticEngine](/TapticEngine)
  - [CIFilter.Generator](/CIFilter_Generator)
  - [CIFilter.Generator.AztecCode](/CIFilter_Generator_AztecCode)
  - [CIFilter.Generator.Checkerboard](/CIFilter_Generator_Checkerboard):
    Discussion
    You can specify the checkerboard size and colors, and the sharpness of the pattern.
  - [CIFilter.Generator.Code128Barcode](/CIFilter_Generator_Code128Barcode):
    Discussion
    Generates an output image representing the input data according to the ISO/IEC 15417:2007 standard. The width of each module (vertical line) of the barcode in the output image is one pixel. The height of the barcode is 32 pixels. To create a barcode from a string or URL, convert it to an NSData object using the NSASCIIStringEncoding string encoding.
  - [CIFilter.Generator.ConstantColor](/CIFilter_Generator_ConstantColor):
    Discussion
    You typically use the output of this filter as the input to another filter.
  - [CIFilter.Generator.LenticularHalo](/CIFilter_Generator_LenticularHalo):
    Discussion
    This filter is typically applied to another image to simulate lens flares and similar effects.
  - [CIFilter.Generator.PDF417Barcode](/CIFilter_Generator_PDF417Barcode):
    Discussion
    Generates an output image representing the input data according to the ISO 15438 standard. PDF417 codes are commonly used in postage, package tracking, personal identification documents, and coffeeshop membership cards. The width and height of each module (square dot) of the code in the output image is one point. To create a PDF417 code from a string or URL, convert it to an NSData object using the NSISOLatin1StringEncoding string encoding.
  - [CIFilter.Generator.QRCode](/CIFilter_Generator_QRCode):
    Discussion
    Generates an output image representing the input data according to the ISO/IEC 18004:2006 standard. The width and height of each module (square dot) of the code in the output image is one point. To create a QR code from a string or URL, convert it to an NSData object using the NSISOLatin1StringEncoding string encoding.
    The inputCorrectionLevel parameter controls the amount of additional data encoded in the output image to provide error correction. Higher levels of error correction result in larger output images but allow larger areas of the code to be damaged or obscured without. There are four possible correction modes (with corresponding error resilience levels):
    L: 7%
    M: 15%
    Q: 25%
    H: 30%
  - [CIFilter.Generator.QRCode.CorrectionLevel](/CIFilter_Generator_QRCode_CorrectionLevel):
    纠错等级
  - [CIFilter.Generator.Random](/CIFilter_Generator_Random)
  - [CIFilter.Generator.StarShine](/CIFilter_Generator_StarShine):
    Discussion
    The output image is typically used as input to another filter.
  - [CIFilter.Generator.Stripes](/CIFilter_Generator_Stripes):
    Discussion
    You can control the color of the stripes, the spacing, and the contrast.
  - [CIFilter.Generator.Sunbeams](/CIFilter_Generator_Sunbeams):
    Discussion
    You typically use the output of the sunbeams filter as input to a composite filter.
  - [CIFilter.Blur](/CIFilter_Blur)
  - [CIFilter.Blur.BoxBlur](/CIFilter_Blur_BoxBlur):
    and later and in iOS 9 and later.
  - [CIFilter.Blur.DiscBlur](/CIFilter_Blur_DiscBlur):
    and later and in iOS 9 and later.
  - [CIFilter.Blur.GaussianBlur](/CIFilter_Blur_GaussianBlur)
  - [CIFilter.Blur.MaskedVariableBlur](/CIFilter_Blur_MaskedVariableBlur):
    Discussion
    Shades of gray in the mask image vary the blur radius from zero (where the mask image is black) to the radius specified in the inputRadius parameter (where the mask image is white).
  - [CIFilter.Blur.MedianFilter](/CIFilter_Blur_MedianFilter):
    Discussion
    The effect is to reduce noise.
  - [CIFilter.Blur.MotionBlur](/CIFilter_Blur_MotionBlur):
    and later and in iOS 9 and later.
  - [CIFilter.Blur.NoiseReduction](/CIFilter_Blur_NoiseReduction):
    Discussion
    Small changes in luminance below that value are considered noise and get a noise reduction treatment, which is a local blur. Changes above the threshold value are considered edges, so they are sharpened.
  - [CIFilter.Blur.ZoomBlur](/CIFilter_Blur_ZoomBlur):
    and later and in iOS 9 and later.
  - [CIFilter.ColorAdjustment](/CIFilter_ColorAdjustment)
  - [CIFilter.ColorAdjustment.ColorClamp](/CIFilter_ColorAdjustment_ColorClamp):
    Discussion
    At each pixel, color component values less than those in inputMinComponents will be increased to match those in inputMinComponents, and color component values greater than those in inputMaxComponents will be decreased to match those in inputMaxComponents.
  - [CIFilter.ColorAdjustment.ColorControls](/CIFilter_ColorAdjustment_ColorControls):
    Discussion
    To calculate saturation, this filter linearly interpolates between a grayscale image (saturation = 0.0) and the original image (saturation = 1.0). The filter supports extrapolation: For values large than 1.0, it increases saturation.
    To calculate contrast, this filter uses the following formula:
    (color.rgb - vec3(0.5)) \* contrast  +  vec3(0.5)
    This filter calculates brightness by adding a bias value:
    color.rgb + vec3(brightness)
  - [CIFilter.ColorAdjustment.ColorMatrix](/CIFilter_ColorAdjustment_ColorMatrix):
    Discussion
    This filter performs a matrix multiplication, as follows, to transform the color vector:
  - [CIFilter.ColorAdjustment.ColorPolynomial](/CIFilter_ColorAdjustment_ColorPolynomial):
    Discussion
    For each pixel, the value of each color component is treated as the input to a cubic polynomial, whose coefficients are taken from the corresponding input coefficients parameter in ascending order. Equivalent to the following formula:
  - [CIFilter.ColorAdjustment.ExposureAdjust](/CIFilter_ColorAdjustment_ExposureAdjust):
    Discussion
    This filter multiplies the color values, as follows, to simulate exposure change by the specified F-stops:
    s.rgb \* pow(2.0, ev)
  - [CIFilter.ColorAdjustment.GammaAdjust](/CIFilter_ColorAdjustment_GammaAdjust):
    Discussion
    This filter is typically used to compensate for nonlinear effects of displays. Adjusting the gamma effectively changes the slope of the transition between black and white. It uses the following formula:
    pow(s.rgb, vec3(power))
    Note
  - [CIFilter.ColorAdjustment.HueAdjust](/CIFilter_ColorAdjustment_HueAdjust):
    Discussion
    This filter essentially rotates the color cube around the neutral axis.
  - [CIFilter.ColorAdjustment.LinearToSRGBToneCurve](/CIFilter_ColorAdjustment_LinearToSRGBToneCurve):
    Available in OS X v10.10 and later and in iOS 7.0 and later.
  - [CIFilter.ColorAdjustment.SRGBToneCurveToLinear](/CIFilter_ColorAdjustment_SRGBToneCurveToLinear):
    Available in OS X v10.10 and later and in iOS 7.0 and later.
  - [CIFilter.ColorAdjustment.TemperatureAndTint](/CIFilter_ColorAdjustment_TemperatureAndTint)
  - [CIFilter.ColorAdjustment.ToneCurve](/CIFilter_ColorAdjustment_ToneCurve):
    Discussion
    The input points are five x,y values that are interpolated using a spline curve. The curve is applied in a perceptual (gamma 2) version of the working space.
  - [CIFilter.ColorAdjustment.Vibrance](/CIFilter_ColorAdjustment_Vibrance)
  - [CIFilter.ColorAdjustment.WhitePointAdjust](/CIFilter_ColorAdjustment_WhitePointAdjust)
  - [CIFilter.ColorEffect](/CIFilter_ColorEffect)
  - [CIFilter.ColorEffect.ColorCrossPolynomial](/CIFilter_ColorEffect_ColorCrossPolynomial):
    Discussion
    Each component in an output pixel out is determined using the component values in the input pixel in according to a polynomial cross product with the input coefficients. That is, the red component of the output pixel is calculated using the inputRedCoefficients parameter (abbreviated rC below) using the following formula:
  - [CIFilter.ColorEffect.ColorCube](/CIFilter_ColorEffect_ColorCube):
    Discussion
    This filter maps color values in the input image to new color values using a three-dimensional color lookup table (also called a CLUT or color cube). For each RGBA pixel in the input image, the filter uses the R, G, and B component values as indices to identify a location in the table; the RGBA value at that location becomes the RGBA value of the output pixel.
    Use the inputCubeData parameter to provide data formatted for use as a color lookup table, and the inputCubeDimension parameter to specify the size of the table. This data should be an array of texel values in 32-bit floating-point RGBA linear premultiplied format. The inputCubeDimension parameter identifies the size of the cube by specifying the length of one side, so the size of the array should be inputCubeDimension cubed times the size of a single texel value. In the color table, the R component varies fastest, followed by G, then B. Listing 1 shows a basic pattern for creating color cube data.
    Listing 1Creating a Color Table for the CIColorCube Filter
  - [CIFilter.ColorEffect.ColorCubeWithColorSpace](/CIFilter_ColorEffect_ColorCubeWithColorSpace):
    Discussion
    See CIColorCube for more details on the color cube operation. To provide a CGColorSpaceRef object as the input parameter, cast it to type id. With the default color space (null), which is equivalent to kCGColorSpaceGenericRGBLinear, this filter’s effect is identical to that of CIColorCube.
    Figure 24 uses the same color cube as Figure 23, but with the sRGB color space.
  - [CIFilter.ColorEffect.ColorInvert](/CIFilter_ColorEffect_ColorInvert)
  - [CIFilter.ColorEffect.ColorMap](/CIFilter_ColorEffect_ColorMap)
  - [CIFilter.ColorEffect.ColorMonochrome](/CIFilter_ColorEffect_ColorMonochrome)
  - [CIFilter.ColorEffect.ColorPosterize](/CIFilter_ColorEffect_ColorPosterize):
    Discussion
    This filter flattens colors to achieve a look similar to that of a silk-screened poster.
  - [CIFilter.ColorEffect.FalseColor](/CIFilter_ColorEffect_FalseColor):
    Discussion
    False color is often used to process astronomical and other scientific data, such as ultraviolet and x-ray images.
  - [CIFilter.ColorEffect.MaskToAlpha](/CIFilter_ColorEffect_MaskToAlpha):
    Discussion
    The white values from the source image produce the inside of the mask; the black values become completely transparent.
  - [CIFilter.ColorEffect.MaximumComponent](/CIFilter_ColorEffect_MaximumComponent)
  - [CIFilter.ColorEffect.MinimumComponent](/CIFilter_ColorEffect_MinimumComponent)
  - [CIFilter.ColorEffect.PhotoEffectChrome](/CIFilter_ColorEffect_PhotoEffectChrome)
  - [CIFilter.ColorEffect.PhotoEffectFade](/CIFilter_ColorEffect_PhotoEffectFade)
  - [CIFilter.ColorEffect.PhotoEffectInstant](/CIFilter_ColorEffect_PhotoEffectInstant)
  - [CIFilter.ColorEffect.PhotoEffectMono](/CIFilter_ColorEffect_PhotoEffectMono)
  - [CIFilter.ColorEffect.PhotoEffectNoir](/CIFilter_ColorEffect_PhotoEffectNoir)
  - [CIFilter.ColorEffect.PhotoEffectProcess](/CIFilter_ColorEffect_PhotoEffectProcess)
  - [CIFilter.ColorEffect.PhotoEffectTonal](/CIFilter_ColorEffect_PhotoEffectTonal)
  - [CIFilter.ColorEffect.PhotoEffectTransfer](/CIFilter_ColorEffect_PhotoEffectTransfer)
  - [CIFilter.ColorEffect.SepiaTone](/CIFilter_ColorEffect_SepiaTone)
  - [CIFilter.ColorEffect.Vignette](/CIFilter_ColorEffect_Vignette)
  - [CIFilter.ColorEffect.VignetteEffect](/CIFilter_ColorEffect_VignetteEffect)
  - [CIFilter.CompositeOperation](/CIFilter_CompositeOperation)
  - [CIFilter.CompositeOperation.AdditionCompositing](/CIFilter_CompositeOperation_AdditionCompositing):
    Discussion
    This filter is typically used to add highlights and lens flare effects. The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.ColorBlendMode](/CIFilter_CompositeOperation_ColorBlendMode):
    Discussion
    This mode preserves the gray levels in the image. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.ColorBurnBlendMode](/CIFilter_CompositeOperation_ColorBurnBlendMode):
    Discussion
    Source image sample values that specify white do not produce a change. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.ColorDodgeBlendMode](/CIFilter_CompositeOperation_ColorDodgeBlendMode):
    Discussion
    Source image sample values that specify black do not produce a change. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.DarkenBlendMode](/CIFilter_CompositeOperation_DarkenBlendMode):
    Discussion
    The result is that the background image samples are replaced by any source image samples that are darker. Otherwise, the background image samples are left unchanged. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.DifferenceBlendMode](/CIFilter_CompositeOperation_DifferenceBlendMode):
    Discussion
    Source image sample values that are black produce no change; white inverts the background color values. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.DivideBlendMode](/CIFilter_CompositeOperation_DivideBlendMode):
    Available in OS X v10.10 and later and in iOS 8.0 and later.
  - [CIFilter.CompositeOperation.ExclusionBlendMode](/CIFilter_CompositeOperation_ExclusionBlendMode):
    Discussion
    Source image sample values that are black do not produce a change; white inverts the background color values. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.HardLightBlendMode](/CIFilter_CompositeOperation_HardLightBlendMode):
    Discussion
    If the source image sample color is lighter than 50% gray, the background is lightened, similar to screening. If the source image sample color is darker than 50% gray, the background is darkened, similar to multiplying. If the source image sample color is equal to 50% gray, the source image is not changed. Image samples that are equal to pure black or pure white result in pure black or white. The overall effect is similar to what you would achieve by shining a harsh spotlight on the source image. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.HueBlendMode](/CIFilter_CompositeOperation_HueBlendMode):
    Discussion
    The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.LightenBlendMode](/CIFilter_CompositeOperation_LightenBlendMode):
    Discussion
    The result is that the background image samples are replaced by any source image samples that are lighter. Otherwise, the background image samples are left unchanged. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.LinearBurnBlendMode](/CIFilter_CompositeOperation_LinearBurnBlendMode):
    Discussion
    The effect of this filter is similar to that of the CIColorBurnBlendMode filter, but more pronounced.
  - [CIFilter.CompositeOperation.LinearDodgeBlendMode](/CIFilter_CompositeOperation_LinearDodgeBlendMode):
    Discussion
    The effect of this filter is similar to that of the CIColorDodgeBlendMode filter, but more pronounced.
  - [CIFilter.CompositeOperation.LuminosityBlendMode](/CIFilter_CompositeOperation_LuminosityBlendMode):
    Discussion
    This mode creates an effect that is inverse to the effect created by the CIColorBlendMode filter. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.MaximumCompositing](/CIFilter_CompositeOperation_MaximumCompositing):
    Discussion
    This is similar to dodging.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.MinimumCompositing](/CIFilter_CompositeOperation_MinimumCompositing):
    Discussion
    This is similar to burning.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.MultiplyBlendMode](/CIFilter_CompositeOperation_MultiplyBlendMode):
    Discussion
    This results in colors that are at least as dark as either of the two contributing sample colors. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.MultiplyCompositing](/CIFilter_CompositeOperation_MultiplyCompositing):
    Discussion
    This filter is typically used to add a spotlight or similar lighting effect to an image.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.OverlayBlendMode](/CIFilter_CompositeOperation_OverlayBlendMode):
    Discussion
    The result is to overlay the existing image samples while preserving the highlights and shadows of the background. The background color mixes with the source image to reflect the lightness or darkness of the background. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.PinLightBlendMode](/CIFilter_CompositeOperation_PinLightBlendMode):
    Available in OS X v10.10 and later and in iOS 8.0 and later.
  - [CIFilter.CompositeOperation.SaturationBlendMode](/CIFilter_CompositeOperation_SaturationBlendMode):
    Discussion
    Areas of the background that have no saturation (that is, pure gray areas) do not produce a change. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.ScreenBlendMode](/CIFilter_CompositeOperation_ScreenBlendMode):
    Discussion
    This results in colors that are at least as light as either of the two contributing sample colors. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.SoftLightBlendMode](/CIFilter_CompositeOperation_SoftLightBlendMode):
    Discussion
    If the source image sample color is lighter than 50% gray, the background is lightened, similar to dodging. If the source image sample color is darker than 50% gray, the background is darkened, similar to burning. If the source image sample color is equal to 50% gray, the background is not changed. Image samples that are equal to pure black or pure white produce darker or lighter areas, but do not result in pure black or white. The overall effect is similar to what you would achieve by shining a diffuse spotlight on the source image. The formula used to create this filter is described in the PDF specification, which is available online from the Adobe Developer Center. See PDF Reference and Adobe Extensions to the PDF Specification.
  - [CIFilter.CompositeOperation.SourceAtopCompositing](/CIFilter_CompositeOperation_SourceAtopCompositing):
    Discussion
    The composite shows the background image and only those portions of the source image that are over visible parts of the background.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.SourceInCompositing](/CIFilter_CompositeOperation_SourceInCompositing):
    Discussion
    The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.SourceOutCompositing](/CIFilter_CompositeOperation_SourceOutCompositing):
    Discussion
    The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.SourceOverCompositing](/CIFilter_CompositeOperation_SourceOverCompositing):
    Discussion
    The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.
  - [CIFilter.CompositeOperation.SubtractBlendMode](/CIFilter_CompositeOperation_SubtractBlendMode):
    Available in OS X v10.10 and later and in iOS 8.0 and later.
  - [CIFilter.DistortionEffect](/CIFilter_DistortionEffect)
  - [CIFilter.DistortionEffect.BumpDistortion](/CIFilter_DistortionEffect_BumpDistortion):
    Discussion
    The bump can be concave or convex.
  - [CIFilter.DistortionEffect.BumpDistortionLinear](/CIFilter_DistortionEffect_BumpDistortionLinear):
    and later.
  - [CIFilter.DistortionEffect.CircleSplashDistortion](/CIFilter_DistortionEffect_CircleSplashDistortion)
  - [CIFilter.DistortionEffect.CircularWrap](/CIFilter_DistortionEffect_CircularWrap):
    Discussion
    The distortion of the image increases with the distance from the center of the circle.
  - [CIFilter.DistortionEffect.Droste](/CIFilter_DistortionEffect_Droste):
    and later and in iOS 9 and later.
  - [CIFilter.DistortionEffect.DisplacementDistortion](/CIFilter_DistortionEffect_DisplacementDistortion):
    Discussion
    The output image has a texture defined by the grayscale values.
  - [CIFilter.DistortionEffect.GlassDistortion](/CIFilter_DistortionEffect_GlassDistortion):
    Discussion
    The raised portions of the output image are the result of applying a texture map.
  - [CIFilter.DistortionEffect.GlassLozenge](/CIFilter_DistortionEffect_GlassLozenge):
    and later and in iOS 9 and later.
  - [CIFilter.DistortionEffect.HoleDistortion](/CIFilter_DistortionEffect_HoleDistortion)
  - [CIFilter.DistortionEffect.LightTunnel](/CIFilter_DistortionEffect_LightTunnel):
    Available in OS X v10.11 and later and in iOS 6.0 and later.
  - [CIFilter.DistortionEffect.PinchDistortion](/CIFilter_DistortionEffect_PinchDistortion)
  - [CIFilter.DistortionEffect.StretchCrop](/CIFilter_DistortionEffect_StretchCrop):
    and later and in iOS 9 and later.
  - [CIFilter.DistortionEffect.TorusLensDistortion](/CIFilter_DistortionEffect_TorusLensDistortion):
    and later and in iOS 9 and later.
  - [CIFilter.DistortionEffect.TwirlDistortion](/CIFilter_DistortionEffect_TwirlDistortion):
    Discussion
    You can specify the number of rotations as well as the center and radius of the effect.
  - [CIFilter.DistortionEffect.VortexDistortion](/CIFilter_DistortionEffect_VortexDistortion):
    Discussion
    You can specify the number of rotations as well the center and radius of the effect.
  - [CIFilter.GeometryAdjustment](/CIFilter_GeometryAdjustment)
  - [CIFilter.GeometryAdjustment.AffineTransform](/CIFilter_GeometryAdjustment_AffineTransform):
    Discussion
    You can scale, translate, or rotate the input image. You can also apply a combination of these operations.
  - [CIFilter.GeometryAdjustment.Crop](/CIFilter_GeometryAdjustment_Crop):
    Discussion
    The size and shape of the cropped image depend on the rectangle you specify.
  - [CIFilter.GeometryAdjustment.LanczosScaleTransform](/CIFilter_GeometryAdjustment_LanczosScaleTransform):
    Discussion
    You typically use this filter to scale down an image.
  - [CIFilter.GeometryAdjustment.PerspectiveCorrection](/CIFilter_GeometryAdjustment_PerspectiveCorrection):
    Discussion
    The extent of the rectangular output image varies based on the size and placement of the specified quadrilateral region in the input image.
  - [CIFilter.GeometryAdjustment.PerspectiveTransform](/CIFilter_GeometryAdjustment_PerspectiveTransform):
    Discussion
    You can use the perspective filter to skew an image.
  - [CIFilter.GeometryAdjustment.PerspectiveTransformWithExtent](/CIFilter_GeometryAdjustment_PerspectiveTransformWithExtent):
    Discussion
    You can use the perspective filter to skew an the portion of the image defined by extent. See CIPerspectiveTransform for an example of the output of this filter when you supply the input image size as the extent.
  - [CIFilter.GeometryAdjustment.StraightenFilter](/CIFilter_GeometryAdjustment_StraightenFilter):
    Discussion
    The image is scaled and cropped so that the rotated image fits the extent of the input image.
  - [CIFilter.Gradient](/CIFilter_Gradient)
  - [CIFilter.Gradient.GaussianGradient](/CIFilter_Gradient_GaussianGradient)
  - [CIFilter.Gradient.LinearGradient](/CIFilter_Gradient_LinearGradient)
  - [CIFilter.Gradient.RadialGradient](/CIFilter_Gradient_RadialGradient):
    Discussion
    It is valid for one of the two circles to have a radius of 0.
  - [CIFilter.Gradient.SmoothLinearGradient](/CIFilter_Gradient_SmoothLinearGradient):
    Discussion
    Where the CILinearGradient filter blends colors linearly (that is, the color at a point 25% along the line between Point 1 and Point 2 is 25% Color 1 and 75% Color 2), this filter blends colors using an S-curve function: the color blend at points less than 50% along the line between Point 1 and Point 2 is slightly closer to Color 1 than in a linear blend, and the color blend at points further than 50% along that line is slightly closer to Color 2 than in a linear blend.
  - [CIFilter.HalftoneEffect](/CIFilter_HalftoneEffect)
  - [CIFilter.HalftoneEffect.CircularScreen](/CIFilter_HalftoneEffect_CircularScreen)
  - [CIFilter.HalftoneEffect.CMYKHalftone](/CIFilter_HalftoneEffect_CMYKHalftone):
    and later and in iOS 9 and later.
  - [CIFilter.HalftoneEffect.DotScreen](/CIFilter_HalftoneEffect_DotScreen)
  - [CIFilter.HalftoneEffect.HatchedScreen](/CIFilter_HalftoneEffect_HatchedScreen)
  - [CIFilter.HalftoneEffect.LineScreen](/CIFilter_HalftoneEffect_LineScreen)
  - [CIFilter.Reduction](/CIFilter_Reduction)
  - [CIFilter.Reduction.AreaAverage](/CIFilter_Reduction_AreaAverage):
    and later and in iOS 9 and later.
  - [CIFilter.Reduction.AreaHistogram](/CIFilter_Reduction_AreaHistogram)
  - [CIFilter.Reduction.RowAverage](/CIFilter_Reduction_RowAverage):
    and later and in iOS 9 and later.
  - [CIFilter.Reduction.ColumnAverage](/CIFilter_Reduction_ColumnAverage):
    and later and in iOS 9 and later.
  - [CIFilter.Reduction.HistogramDisplayFilter](/CIFilter_Reduction_HistogramDisplayFilter):
    Discussion
    The input image should be a one-dimensional image in which each pixel contains data (per component) for one “bucket” of the histogram; you can produce such an image using the CIAreaHistogram filter. The width of the output image is the same as that of the input image, and its height is the value of the inputHeight parameter.
  - [CIFilter.Reduction.AreaMaximum](/CIFilter_Reduction_AreaMaximum)
  - [CIFilter.Reduction.AreaMinimum](/CIFilter_Reduction_AreaMinimum):
    Discussion
    Image component values should range from 0.0 to 1.0, inclusive.
  - [CIFilter.Reduction.AreaMaximumAlpha](/CIFilter_Reduction_AreaMaximumAlpha):
    Discussion
    If more than one pixel exists with the maximum alpha value, Core Image returns the vector that has the lowest x and y coordinate. Image component values should range from 0.0 to 1.0, inclusive.
  - [CIFilter.Reduction.AreaMinimumAlpha](/CIFilter_Reduction_AreaMinimumAlpha):
    Discussion
    If more than one pixel exists with the minimum alpha value, Core Image returns the vector that has the lowest x and y coordinate. Image component values should range from 0.0 to 1.0, inclusive.
  - [CIFilter.Sharpen](/CIFilter_Sharpen)
  - [CIFilter.Sharpen.SharpenLuminance](/CIFilter_Sharpen_SharpenLuminance):
    Discussion
    It operates on the luminance of the image; the chrominance of the pixels remains unaffected.
  - [CIFilter.Sharpen.UnsharpMask](/CIFilter_Sharpen_UnsharpMask)
  - [CIFilter.Stylize](/CIFilter_Stylize)
  - [CIFilter.Stylize.BlendWithAlphaMask](/CIFilter_Stylize_BlendWithAlphaMask):
    Discussion
    When a mask alpha value is 0.0, the result is the background. When the mask alpha value is 1.0, the result is the image.
  - [CIFilter.Stylize.BlendWithMask](/CIFilter_Stylize_BlendWithMask):
    Discussion
    When a mask value is 0.0, the result is the background. When the mask value is 1.0, the result is the image.
  - [CIFilter.Stylize.Bloom](/CIFilter_Stylize_Bloom)
  - [CIFilter.Stylize.ComicEffect](/CIFilter_Stylize_ComicEffect):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.Convolution3X3](/CIFilter_Stylize_Convolution3X3):
    Discussion
    A convolution filter generates each output pixel by summing all elements in the element-wise product of two matrices—a weight matrix and a matrix containing the neighborhood surrounding the corresponding input pixel—and adding a bias. This operation is performed independently for each color component (including the alpha component), and the resulting value is clamped to the range between 0.0 and 1.0. You can create many types of image processing effects using different weight matrices, such as blurring, sharpening, edge detection, translation, and embossing.
    This filter uses a 3x3 weight matrix and the 3x3 neighborhood surrounding an input pixel (that is, the pixel itself and those within a distance of one pixel horizontally or vertically).
    If you want to preserve the overall brightness of the image, ensure that the sum of all values in the weight matrix is 1.0. You may find it convenient to devise a weight matrix without this constraint and then normalize it by dividing each element by the sum of all elements, as shown in the figure below.
  - [CIFilter.Stylize.Convolution5X5](/CIFilter_Stylize_Convolution5X5):
    Discussion
    A convolution filter generates each output pixel by summing all elements in the element-wise product of two matrices—a weight matrix and a matrix containing the neighborhood surrounding the corresponding input pixel—and adding a bias. This operation is performed independently for each color component (including the alpha component), and the resulting value is clamped to the range between 0.0 and 1.0. You can create many types of image processing effects using different weight matrices, such as blurring, sharpening, edge detection, translation, and embossing.
    This filter uses a 5x5 weight matrix and the 5x5 neighborhood surrounding an input pixel (that is, the pixel itself and those within a distance of two pixels horizontally or vertically).
    If you want to preserve the overall brightness of the image, ensure that the sum of all values in the weight matrix is 1.0. You may find it convenient to devise a weight matrix without this constraint and then normalize it by dividing each element by the sum of all elements.
  - [CIFilter.Stylize.Convolution7X7](/CIFilter_Stylize_Convolution7X7):
    Discussion
    A convolution filter generates each output pixel by summing all elements in the element-wise product of two matrices—a weight matrix and a matrix containing the neighborhood surrounding the corresponding input pixel—and adding a bias. This operation is performed independently for each color component (including the alpha component), and the resulting value is clamped to the range between 0.0 and 1.0. You can create many types of image processing effects using different weight matrices, such as blurring, sharpening, edge detection, translation, and embossing.
    This filter uses a 7x7 weight matrix and the 7x7 neighborhood surrounding an input pixel (that is, the pixel itself and those within a distance of three pixels horizontally or vertically).
    If you want to preserve the overall brightness of the image, ensure that the sum of all values in the weight matrix is 1.0. You may find it convenient to devise a weight matrix without this constraint and then normalize it by dividing each element by the sum of all elements.
  - [CIFilter.Stylize.Convolution9Horizontal](/CIFilter_Stylize_Convolution9Horizontal):
    Discussion
    A convolution filter generates each output pixel by summing all elements in the element-wise product of two matrices—a weight matrix and a matrix containing the neighborhood surrounding the corresponding input pixel—and adding a bias. This operation is performed independently for each color component (including the alpha component), and the resulting value is clamped to the range between 0.0 and 1.0. You can create many types of image processing effects using different weight matrices, such as blurring, sharpening, edge detection, translation, and embossing.
    This filter uses a 9x1 weight matrix and the 9x1 neighborhood surrounding an input pixel (that is, the pixel itself and those within a distance of four pixels horizontally). Unlike convolution filters which use square matrices, this filter can only produce effects along a horizontal axis, but it can be combined with CIConvolution9Vertical to approximate the effect of certain 9x9 weight matrices.
    If you want to preserve the overall brightness of the image, ensure that the sum of all values in the weight matrix is 1.0. You may find it convenient to devise a weight matrix without this constraint and then normalize it by dividing each element by the sum of all elements.
  - [CIFilter.Stylize.Convolution9Vertical](/CIFilter_Stylize_Convolution9Vertical):
    Discussion
    A convolution filter generates each output pixel by summing all elements in the element-wise product of two matrices—a weight matrix and a matrix containing the neighborhood surrounding the corresponding input pixel—and adding a bias. This operation is performed independently for each color component (including the alpha component), and the resulting value is clamped to the range between 0.0 and 1.0. You can create many types of image processing effects using different weight matrices, such as blurring, sharpening, edge detection, translation, and embossing.
    This filter uses a 1x9 weight matrix and the 1x9 neighborhood surrounding an input pixel (that is, the pixel itself and those within a distance of four pixels vertically). Unlike convolution filters which use square matrices, this filter can only produce effects along a vertical axis, but it can be combined with CIConvolution9Vertical to approximate the effect of certain 9x9 weight matrices.
    If you want to preserve the overall brightness of the image, ensure that the sum of all values in the weight matrix is 1.0. You may find it convenient to devise a weight matrix without this constraint and then normalize it by dividing each element by the sum of all elements.
  - [CIFilter.Stylize.Crystallize](/CIFilter_Stylize_Crystallize):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.DepthOfField](/CIFilter_Stylize_DepthOfField):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.Edges](/CIFilter_Stylize_Edges):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.EdgeWork](/CIFilter_Stylize_EdgeWork):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.Gloom](/CIFilter_Stylize_Gloom)
  - [CIFilter.Stylize.HeightFieldFromMask](/CIFilter_Stylize_HeightFieldFromMask):
    Discussion
    The white values of the mask define those pixels that are inside the height field while the black values define those pixels that are outside. The field varies smoothly and continuously inside the mask, reaching the value 0 at the edge of the mask. You can use this filter with the CIShadedMaterial filter to produce extremely realistic shaded objects.
  - [CIFilter.Stylize.HexagonalPixellate](/CIFilter_Stylize_HexagonalPixellate):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.HighlightShadowAdjust](/CIFilter_Stylize_HighlightShadowAdjust)
  - [CIFilter.Stylize.LineOverlay](/CIFilter_Stylize_LineOverlay):
    Discussion
    The portions of the image that are not outlined are transparent.
  - [CIFilter.Stylize.Pixellate](/CIFilter_Stylize_Pixellate)
  - [CIFilter.Stylize.Pointillize](/CIFilter_Stylize_Pointillize):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.ShadedMaterial](/CIFilter_Stylize_ShadedMaterial):
    Discussion
    The height field is defined to have greater heights with lighter shades, and lesser heights (lower areas) with darker shades. You can combine this filter with the CIHeightFieldFromMask filter to produce quick shadings of masks, such as text.
    This filter sets the input image as a height-field (multiplied by the scale parameter), and computes a normal vector for each pixel. It then uses that normal vector to look up the reflected color for that direction in the input shading image.
    The input shading image contains the picture of a hemisphere, which defines the way the surface is shaded. The look-up coordinate for a normal vector is:
    (normal.xy + 1.0) \* 0.5 \* vec2(shadingImageWidth, shadingImageHeight)
  - [CIFilter.Stylize.SpotColor](/CIFilter_Stylize_SpotColor):
    and later and in iOS 9 and later.
  - [CIFilter.Stylize.SpotLight](/CIFilter_Stylize_SpotLight):
    and later and in iOS 9 and later.
  - [CIFilter.TileEffect](/CIFilter_TileEffect)
  - [CIFilter.TileEffect.AffineClamp](/CIFilter_TileEffect_AffineClamp):
    Discussion
    This filter performs similarly to the CIAffineTransform filter except that it produces an image with infinite extent. You can use this filter when you need to blur an image but you want to avoid a soft, black fringe along the edges.
  - [CIFilter.TileEffect.AffineTile](/CIFilter_TileEffect_AffineTile)
  - [CIFilter.TileEffect.EightfoldReflectedTile](/CIFilter_TileEffect_EightfoldReflectedTile)
  - [CIFilter.TileEffect.FourfoldReflectedTile](/CIFilter_TileEffect_FourfoldReflectedTile)
  - [CIFilter.TileEffect.FourfoldRotatedTile](/CIFilter_TileEffect_FourfoldRotatedTile)
  - [CIFilter.TileEffect.FourfoldTranslatedTile](/CIFilter_TileEffect_FourfoldTranslatedTile)
  - [CIFilter.TileEffect.GlideReflectedTile](/CIFilter_TileEffect_GlideReflectedTile)
  - [CIFilter.TileEffect.Kaleidoscope](/CIFilter_TileEffect_Kaleidoscope):
    and later and in iOS 9 and later.
  - [CIFilter.TileEffect.OpTile](/CIFilter_TileEffect_OpTile):
    and later and in iOS 9 and later.
  - [CIFilter.TileEffect.ParallelogramTile](/CIFilter_TileEffect_ParallelogramTile):
    and later and in iOS 9 and later.
  - [CIFilter.TileEffect.PerspectiveTile](/CIFilter_TileEffect_PerspectiveTile)
  - [CIFilter.TileEffect.SixfoldReflectedTile](/CIFilter_TileEffect_SixfoldReflectedTile)
  - [CIFilter.TileEffect.SixfoldRotatedTile](/CIFilter_TileEffect_SixfoldRotatedTile)
  - [CIFilter.TileEffect.TriangleKaleidoscope](/CIFilter_TileEffect_TriangleKaleidoscope):
    Available in OS X v10.11 and later and in iOS 6.0 and later.
  - [CIFilter.TileEffect.TriangleTile](/CIFilter_TileEffect_TriangleTile):
    and later and in iOS 9 and later.
  - [CIFilter.TileEffect.TwelvefoldReflectedTile](/CIFilter_TileEffect_TwelvefoldReflectedTile)
  - [CIFilter.Transition](/CIFilter_Transition)
  - [CIFilter.Transition.AccordionFoldTransition](/CIFilter_Transition_AccordionFoldTransition):
    Available in OS X v10.10 and later and in iOS 8.0 and later.
  - [CIFilter.Transition.BarsSwipeTransition](/CIFilter_Transition_BarsSwipeTransition)
  - [CIFilter.Transition.CopyMachineTransition](/CIFilter_Transition_CopyMachineTransition)
  - [CIFilter.Transition.DisintegrateWithMaskTransition](/CIFilter_Transition_DisintegrateWithMaskTransition)
  - [CIFilter.Transition.DissolveTransition](/CIFilter_Transition_DissolveTransition)
  - [CIFilter.Transition.FlashTransition](/CIFilter_Transition_FlashTransition):
    Discussion
    The flash originates from a point you specify. Small at first, it rapidly expands until the image frame is completely filled with the flash color. As the color fades, the target image begins to appear.
  - [CIFilter.Transition.ModTransition](/CIFilter_Transition_ModTransition)
  - [CIFilter.Transition.PageCurlTransition](/CIFilter_Transition_PageCurlTransition):
    and later and in iOS 9 and later.
  - [CIFilter.Transition.PageCurlWithShadowTransition](/CIFilter_Transition_PageCurlWithShadowTransition):
    and later and in iOS 9 and later.
  - [CIFilter.Transition.RippleTransition](/CIFilter_Transition_RippleTransition):
    and later and in iOS 9 and later.
  - [CIFilter.Transition.SwipeTransition](/CIFilter_Transition_SwipeTransition)
  - [SFSymbol](/SFSymbol)
  - [UIImage.OverlayAlignment](/UIImage_OverlayAlignment)
  - [UICollectionView.KindType](/UICollectionView_KindType):
    SupplementaryView regist type
  - [UIScrollView.ScrollDirection](/UIScrollView_ScrollDirection)

# Protocols

  - [StemCompatible](/StemCompatible)
  - [StemValueCompatible](/StemValueCompatible)
  - [NoticeProtocol](/NoticeProtocol)
  - [NoticeParsable](/NoticeParsable)
  - [NoticeNotificationParsable](/NoticeNotificationParsable)
  - [NoticeCustomParsable](/NoticeCustomParsable)
  - [JSONSubscriptType](/JSONSubscriptType)
  - [CIFilterContainerProtocol](/CIFilterContainerProtocol)
  - [STNibProtocol](/STNibProtocol)
  - [STViewProtocol](/STViewProtocol)

# Operators

  - [+(lhs:rhs:)](/+\(lhs:rhs:\))
  - [+=(lhs:rhs:)](/+=\(lhs:rhs:\))
  - [-(lhs:rhs:)](/-\(lhs:rhs:\))
  - [-=(lhs:rhs:)](/-=\(lhs:rhs:\))
  - [==(lhs:rhs:)](/==\(lhs:rhs:\))
  - [==(lsh:rsh:)](/==\(lsh:rsh:\))
  - [==(lhs:rhs:)](/==\(lhs:rhs:\))
  - [\<=(lhs:rhs:)](/%3C=\(lhs:rhs:\))
  - [\>=(lhs:rhs:)](/%3E=\(lhs:rhs:\))
  - [\>(lhs:rhs:)](/%3E\(lhs:rhs:\))
  - [\<(lhs:rhs:)](/%3C\(lhs:rhs:\))

# Global Typealiases

  - [JSONIndex](/JSONIndex)
  - [JSONRawIndex](/JSONRawIndex)
