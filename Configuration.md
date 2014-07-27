# Parser keywords
## Polarity
    HIGHActiveSuffix=_pi
    LOWActiveSuffix=_ni

Define HIGH and LOW active suffix according to your naming convention. A LOW active port will have a "negation circle" at its connector.


| Attribute         | Possible Values | Default value |
|-------------------|:---------------:|---------------|
| HIGHActiveSuffix  | string          | _pi           |
| LOWActiveSuffix   | string          | _ni           |


## CLOCK and RESET port
    resetName=rst_ni
    clockName=clk_i

You may specify “special ports”. Currently there are two ports which are handled differently:

Define ```resetName``` so that VOG's parser may look for a reset port. 
The reset port is always placed at the bottom center of a entity and its connector faces downward.  
Define ```clockName``` so that VOG's parser may look for a clock port. 
The clock port is always placed as the very last port on the left side of the entity. Additionally a triangle is placed in front of its name.

| Attribute         | Possible Values | Default value |
|-------------------|-----------------|---------------|
| resetName        | string | rst_ni |
| clockName   | string      | clk_i |


# Label
    default_label=label

If you want to display a label above the entity you have to set the ```default_label``` key.

| Attribute         | Possible Values | Default value |
|-------------------|-----------------|---------------|
| default_label        | string | `<empty>` |

# Graphical appearance

Refer to the following figure in order to change the output formatting ot the graphics
[[/images/entity_configuration.png]]

## Text
Each text element has these configuration keys to control its behaviour
 
Currently you can adjust the attributes for the following text fields: `label`, `entity`, `port`, `genericSignal`, and `vector`.

| Attribute    | Possible Values | Default value |
|--------------|-----------------|---------------|
| fontFamily   | The name of a font-family, like "Times", "Courier New", "Arial", etc. | Arial |
| fontSize     | Floating point number + unit, e.g. 11.5pt | 10pt / 12pt (*) |
| fontWeight   | normal, bold, bolder, lighter | normal / bold (*)|

(*) `label`, `genericSignal`, and `vector` use 10pt. `entity` uses bold

### Example configuration
    entity.fontFamily=Arial
    entity.fontSize=12pt
    entity.fontWeight=bold

## Shapes
The shapes can be controlled with the following attributes

| Attribute    | Possible Values |
|--------------|-----------------|
| stroke       | none, solid, dashed, dotted |
| strokeWidth  | Floating point number + unit, e.g. 0.1cm, 5mm, etc. |
| strokeColor  | RGB Color as HEX number |
| fill         | none, solid |
| fillColor    | RGB Color as HEX number |

Currently you can adjust the attributes for the following shapes: `label`, `entity`, `port`, `connector`, `generics`, and `genericSignal`.

### Example configuration
    entity.stroke=solid
    entity.strokeWidth=0.05cm
    entity.strokeColor=#000000
    entity.fill=solid
    entity.fillColor=#FFFFFF

# Table code generation
## Output formtas
### Wiki Markup

To enable the markup table code generation you have to enable it via

    DokuWiki.enableExport=1

This will create a text file with the markup. You may specify a directory where this text file should placed.

| Attribute             | Possible Values | Default value |
|-----------------------|:---------------:|:-------------:|
| DokuWiki.enableExport | 0 / 1           | 0             |
| DokuWiki.outputPath   | string          | dokuwiki      |

### Markdown

To enable the markdown table code generation you have to enable it via

    Markdown.enableExport=1

This will create a text file with the markdown. You may specify a directory where this text file should placed.

| Attribute             | Possible Values | Default value |
|-----------------------|:---------------:|:-------------:|
| Markdown.enableExport | 0 / 1           | 0             |
| Markdown.outputPath   | string          | markdown      |


### LaTeX

To enable the LaTeX table code generation you have to enable it via

    LaTeX.enableExport=1

This will create a text file with the latex code. You may specify a directory where this text file should placed. Additionally you can set if a `table` environment should be created and if this table should be centered and contain a caption and label.

| Attribute          | Possible Values | Default value |
|--------------------|:---------------:|:-------------:|
| LaTeX.enableExport | 0 / 1           | 0             |
| LaTeX.outputPath   | string          | latex         |
| LaTeX.addTable     | 0 / 1           | 1             |
| LaTeX.centering    | 0 / 1           | 1             |
| LaTeX.caption      | 0 / 1           | 1             |
| LaTeX.label        | 0 / 1           | 1             |


## Data fields

AVENTR can generate a table for your VHDL entity with the following data fields:

| Name        | Type      | Direction | Polarity | Description | Blank1 | Blank2 |
|-------------|-----------|-----------|----------|-------------|--------|--------|

The order of the columns can not be changed, however you may select which columns you want to show. You may add three additional (empty) columns `Description`, `Blank1`, and `Blank2`.

| Attribute               | Possible Values | Default value |
|-------------------------|:---------------:|:-------------:|
| Table.exportType        | 0 / 1           | 1             |
| Table.exportDirection   | 0 / 1           | 1             |
| Table.exportPolarity    | 0 / 1           | 1             |
| Table.exportDescription | 0 / 1           | 1             |
| Table.exportBlank1      | 0 / 1           | 0             |
| Table.exportBlank2      | 0 / 1           | 0             |

## Generic signals

AVENTR can generate a additional table for generic signals used by your entity with the following data fields:

| Name        | Type | Default value |
|-------------|------|---------------|


| Attribute            | Possible Values | Default value |
|----------------------|:---------------:|:-------------:|
| Table.exportGenerics | 0 / 1           | 1             |

**NOTE:** The formatting of the generics table is the same as for the normal ports. However the generic table isn't affected by the combineNameAndType property.

## Formatting

All text fields can be formatted. The corresponding configuration keys are pretty self-explanatory.
You can center a specific column and define whether the column headers should be written bold or not.

| Attribute                         | Possible Values | Default value |
|-----------------------------------|:---------------:|:-------------:|
| Table.centeredName                | 0 / 1           | 0             |
| Table.centeredType                | 0 / 1           | 0             |
| Table.centeredDirection           | 0 / 1           | 1             |
| Table.centeredPolarity            | 0 / 1           | 1             |
| Table.centeredDescription         | 0 / 1           | 0             |
| Table.centeredBlank               | 0 / 1           | 0             |
| Table.centeredGenericName         | 0 / 1           | 0             |
| Table.centeredGenericType         | 0 / 1           | 0             |
| Table.centeredGenericDefaultValue | 0 / 1           | 0             |
| Table.boldHeadings                | 0 / 1           | 1             |

## Column headers and captions

You may specify your own captions for column headings, port directions and polarity.

| Attribute                         | Possible Values | Default value |
|-----------------------------------|:---------------:|---------------|
| Table.Name_heading                | string          | Name          |
| Table.Type_heading                | string          | Type          |
| Table.Direction_heading           | string          | Direction     |
| Table.Polarity_heading            | string          | Polarity      |
| Table.Description_heading         | string          | Description   |
| Table.Blank1_heading              | string          | Blank         |
| Table.Blank2_heading              | string          | Blank         |
| Table.GenericName                 | string          | Name          |
| Table.GenericType                 | string          | Type          |
| Table.GenericDefaultValue         | string          | Default value |

## Polarity

If polarity suffixes are specified signals can be marked HIGH or LOW active.

You may define what information is displayed if a port is HIGH or LOW active (e.g. 'H' or '1' for a HIGH active signal).

| Attribute                         | Possible Values | Default value |
|-----------------------------------|:---------------:|---------------|
| Table.caption_HIGHactive          | string          | HIGH          |
| Table.caption_LOWactive           | string          | LOW           |

## Vector type appearance

There are several ways to display a vector.

| Attribute                         | Possible Values | Default value |
|-----------------------------------|:---------------:|---------------|
| Table.combineNameAndType          | 0 / 1           | 0             |
| Table.showArrayLength             | 0 / 1           | 1             |
| Table.arrayNotation               | 0 / 1           | 1             |


### Seperate name and type without vector information

    combineNameAndType=0               
    showArrayLength=0                  
    arrayNotation=0                    

| Name        | Type                   |
|-------------|------------------------|
|count_o      | std_ulogic_vector      |

#### Combined name and type with vector information [START : END]

    combineNameAndType=1               
    showArrayLength=1                  
    arrayNotation=0                    

| Name        |
|-------------|
|count_o[7:0] |

#### Combined name and type with vector information [LENGTH]
  
    combineNameAndType=1               
    showArrayLength=1                 
    arrayNotation=1                    

| Name        |
|-------------|
|count_o[8]   |

#### Seperate name and type with vector information [START : END]

    combineNameAndType=0               
    showArrayLength=1                  
    arrayNotation=0                    

| Name        | Type                   |
|-------------|------------------------|
|count_o      | std_ulogic_vector[7:0] |

#### Seperate name and type with vector information [LENGTH]

    combineNameAndType=0               
    showArrayLength=1                  
    arrayNotation=1                    

| Name        | Type                   |
|-------------|------------------------|
|count_o      | std_ulogic_vector[8]   |


# FODG

| Attribute         | Possible Values | Default value |
|-------------------|:---------------:|:-------------:|
| FODG.enableExport | 0 / 1           | 1             |
| FODG.outputPath   | string          | fodg          |

# SVG

| Attribute        | Possible Values | Default value |
|------------------|:---------------:|:-------------:|
| SVG.enableExport | 0 / 1           | 1             |
| SVG.outputPath   | string          | svg           |

# PNG conversion

| Attribute        | Possible Values | Default value |
|------------------|:---------------:|:-------------:|
| PNG.enableExport | 0 / 1           | 1             |
| PNG.outputPath   | string          | png           |

**NOTE:** To use the PNG export you have to add the path to your OpenOffice/LibreOffice installation to the config file.

# OpenOffice/LibreOffice installation

| Attribute        | Possible Values | Default value    |
|------------------|:---------------:|:----------------:|
| PATH.soffice     | string          | /usr/bin/soffice |

