# Construction and Conversion


## Available colorspaces

The colorspaces used by Colors are defined in [ColorTypes](https://github.com/JuliaGraphics/ColorTypes.jl). Briefly, the defined spaces are:

- Red-Green-Blue spaces: `RGB`, `BGR`, `XRGB`, `RGBX`, `RGB24`, plus transparent versions `ARGB`, `RGBA`, `ABGR`, `BGRA`, and `ARGB32`.

- `HSV`, `HSL`, `HSI`, plus all 6 transparent variants (`AHSV`, `HSVA`, `AHSL`, `HSLA`, `AHSI`, `HSIA`)
```@example cross
using Colors # hide
using Main: CrossSectionalCharts # hide
CrossSectionalCharts.crosssection(HSV) # hide
```
```@example cross
CrossSectionalCharts.crosssection(HSL) # hide
```
```@example cross
CrossSectionalCharts.crosssection(HSI) # hide
```
- `XYZ`, `xyY`, `LMS` and all 6 transparent variants

- `Lab`, `Luv`, `LCHab`, `LCHuv` and all 8 transparent variants
```@example cross
CrossSectionalCharts.crosssection(Lab) # hide
```
```@example cross
CrossSectionalCharts.crosssection(Luv) # hide
```
```@example cross
CrossSectionalCharts.crosssection(LCHab) # hide
```
```@example cross
CrossSectionalCharts.crosssection(LCHuv) # hide
```
- `Oklab`, `Oklch` and their transparent variants
```@example cross
CrossSectionalCharts.crosssection(Oklab) # hide
```
```@example cross
CrossSectionalCharts.crosssection(Oklch) # hide
```
- `CAM16UCS`, `JMhCAM16UCS` and their transparent variants
```@example cross
CrossSectionalCharts.crosssection(CAM16UCS) # hide
```
```@example cross
CrossSectionalCharts.crosssection(JMhCAM16UCS) # hide
```
- `sUCS`, `IChsUCS` and their transparent variants
```@example cross
CrossSectionalCharts.crosssection(sUCS) # hide
```
```@example cross
CrossSectionalCharts.crosssection(IChsUCS) # hide
```
- `DIN99`, `DIN99d`, `DIN99o` and all 6 transparent variants

- Storage formats `YIQ`, `YCbCr` and their transparent variants
```@example cross
CrossSectionalCharts.crosssection(YIQ) # hide
```
```@example cross
CrossSectionalCharts.crosssection(YCbCr) # hide
```
- `Gray`, `Gray24`, and the transparent variants `AGray`, `GrayA`, and `AGray32`.


## Color Parsing

You can parse any [CSS color specification](https://developer.mozilla.org/en-US/docs/CSS/color)
with the exception of `currentColor`. You can construct colors from strings
using the [`@colorant_str`](@ref) macro and the [`parse`](@ref) function.

```jldoctest example
julia> using Colors

julia> colorant"red" # named color
RGB{N0f8}(1.0, 0.0, 0.0)

julia> parse(Colorant, "DeepSkyBlue") # color names are case-insensitive
RGB{N0f8}(0.0, 0.749, 1.0)

julia> colorant"#FF0000" # 6-digit hex notation
RGB{N0f8}(1.0, 0.0, 0.0)

julia> colorant"#f00" # 3-digit hex notation
RGB{N0f8}(1.0, 0.0, 0.0)

julia> colorant"rgb(255,0,0)" # rgb() notation with integers in [0, 255]
RGB{N0f8}(1.0, 0.0, 0.0)

julia> colorant"rgba(255,0,0,0.6)" # with alpha in [0, 1]
RGBA{N0f8}(1.0, 0.0, 0.0, 0.6)

julia> colorant"rgba(100%,80%,0.0%,0.6)" # with percentages
RGBA{N0f8}(1.0, 0.8, 0.0, 0.6)

julia> parse(ARGB, "rgba(255,0,0,0.6)") # you can specify the return type
ARGB{N0f8}(1.0, 0.0, 0.0, 0.6)

julia> colorant"hsl(120, 100%, 25%)" # hsl() notation
HSL{Float32}(120.0, 1.0, 0.25)

julia> colorant"hsla(120, 100%, 25%, 60%)" # hsla() notation
HSLA{Float32}(120.0, 1.0, 0.25, 0.6)

julia> colorant"transparent" # transparent "black"
RGBA{N0f8}(0.0, 0.0, 0.0, 0.0)
```

All CSS/SVG named colors are supported, in addition to X11 named colors, when their definitions do not clash with SVG.
You can find all names and their color swatches in [Named Colors](@ref) page.

When writing functions the `colorant"red"` version is preferred, because the slow step runs when the code is parsed (i.e., during compilation rather than run-time).

The element types of the return types depend on the colorspaces, i.e. the `hsl()`
and `hsla()` notations return `HSL`/`HSLA` colors with `Float32` elements, and
other notations return `RGB`/`RGBA` colors with `N0f8` elements. The result
colors can be converted to `RGB{N0f16}` (for example) using:

```jldoctest example
julia> using FixedPointNumbers

julia> RGB{N0f16}(colorant"indianred")
RGB{N0f16}(0.80392, 0.36078, 0.36078)
```
or
```jldoctest example
julia> parse(RGB{N0f16}, "indianred")
RGB{N0f16}(0.80392, 0.36078, 0.36078)
```


You can convert colors to hexadecimal strings using the [`hex`](@ref) function.
Note that the conversion result does not have the prefix `"#"`.

```jldoctest example
julia> col = colorant"#C0FFEE"
RGB{N0f8}(0.753, 1.0, 0.933)

julia> hex(col)
"C0FFEE"
```

## Color Conversions

Colors.jl allows you to convert from one colorspace to another using the `convert` function.

For example:

```jldoctest example
julia> convert(RGB, HSL(270, 0.5, 0.5)) # without the element type
RGB{Float64}(0.5, 0.25, 0.75)

julia> convert(RGB{N0f8}, HSL(270, 0.5, 0.5)) # with the element type
RGB{N0f8}(0.502, 0.251, 0.749)
```

Depending on the source and destination colorspace, this may not be perfectly lossless.

!!! note
    The coordinates of `CAM16UCS` and `JMhCAM16UCS` depend on viewing conditions.
    The conversions assume the conditions recommended for sRGB, i.e. the D65
    whitepoint, an adapting luminance of 64/(5π) ≈ 4 cd/m² (an ambient
    illuminance of 64 lx), a background with the relative luminance of 20% and an
    average surround. Since the adaptation to the white is incomplete under these
    conditions, neutral colors have slightly non-zero `a` and `b` components.

!!! note
    `CAM16UCS` applies the CAM16-UCS formulas of Li et al. (2017) to CIECAM16, the
    version of CAM16 standardized in CIE 248:2022. CIECAM16 makes the
    post-adaptation compression linear for very small and very large cone
    responses, so that the conversions stay finite and invertible. For colors
    within the sRGB gamut, the results agree with the original CAM16 except for
    very dark colors (relative luminance below about 2%), where implementations
    based on the original CAM16 give different values.

## Transparent - Opaque Conversions

Colors.jl allows you to convert colors to transparent or opaque types.

```jldoctest example
julia> col = colorant"yellow"
RGB{N0f8}(1.0, 1.0, 0.0)

julia> transparent = alphacolor(col, 0.5)  # or coloralpha(col)
ARGB{N0f8}(1.0, 1.0, 0.0, 0.502)

julia> opaque = color(transparent)
RGB{N0f8}(1.0, 1.0, 0.0)
```

## Conversion to/from linear RGB

By default, `RGB` is interpreted as representing the sRGB color space, but it
can also be used to represent other RGB color spaces, such as Adobe RGB or
DCI-P3.

For interpolation in linear RGB or when working with other RGB color spaces,
you can convert RGB colors to and from linear RGB.

```jldoctest example
julia> to_linear_rgb(RGB{Float32}(1.0, 0.5, 0.0)) # from sRGB to linear RGB
RGB{Float32}(1.0, 0.21404114, 0.0)

julia> from_linear_rgb(RGB{Float32}(1.0, 0.21404114, 0.0)) # from linear RGB to sRGB
RGB{Float32}(1.0, 0.5, 0.0)
```

!!! note
    `to_linear_rgb` and `from_linear_rgb` apply only a transfer function (or
    its inverse).
    They do not convert between RGB primaries or white points.

---

```@docs
@colorant_str
parse
hex
normalize_hue
mean_hue
to_linear_rgb
from_linear_rgb
Colors.AbstractTransferFunction
Colors.TransferFunction
Colors.to_linear
Colors.from_linear
```
