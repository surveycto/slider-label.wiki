The slider-label field plug-in provides a slider with an option for markers allowing you to select a numeric value within a given range.

![Screenshot of sliders](https://github.com/surveycto/slider-label/blob/master/extras/slider-label.jpg)

The slider will enable more subjective ratings primarily for a numeric range of values. As slider scales use numbers instead of text, they can easily be used across multiple languages without misinterpretation or mistranslation.

Also consider the likert appearance option for [select_one fields](https://docs.surveycto.com/02-designing-forms/01-core-concepts/03h.field-types-select-one.html) as an alternative. However, use the slider field plug-in for wider numeric value ranges, and for ease of use, as it allows the user to slide their finger on screen, or with their mouse cursor, to refine their response.

## Getting Started

First, download the [field plug-in zip file](https://github.com/surveycto/slider-label/blob/master/slider-label.fieldplugin.zip) from the GitHub repository. An [example form](https://github.com/surveycto/slider-label/raw/master/extras/example-form/Example%20form%20-%20slider-label.xlsx) in Excel format is also available for quick testing.

Secondly, you will have to attach the field plug-in zip file to your form, and the name of the plug-in must be specified in a field's _appearance_ parameter, with the prefix "custom-".

Thirdly, the **slider-label** field plug-in also requires three parameters to be specified, with a fourth and fifth that are optional:

1. `min`: The lowest value in the range of permitted values.
2. `max`: The greatest value in the range of permitted values.
3. `markers`: can take three values. -none - slider will have no markers. -yes - slider will have markers at set intervals (determined by the step parameter). -labels - slider will have labels and markers.
4. `step`: The step attribute is a number that specifies the granularity that the value must adhere to. The default is 1 for integer fields and 0.1 for decimal fields. The step value also determines the number of markers and labels that appear on the slider
5. `display_value` (optional): use this to display the current value of the slider below the slider.

All the above parameters can be dynamically be populated with values entered into fields in the form design. The [product documentation](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/06.using-field-plug-ins.html) has specific instructions on parameters but in the end, your plug-in should be something like the any of following:

> * `custom-slider(min="0", max="1", markers=”none” step=0.01)` - specify these parameters for a decimal field to get 100 steps/degrees between 0 and 1 with no markers.
> * `custom-slider(min="0", max="10", markers="labels", step=1, display_value='yes')` – with the markers parameter set to labels, the slider will show markers at labels at all integer values between 0 and 1, since the step parameter is 1 It will also display the current value of the slider below the slider since the display_value parameter is set to yes
> * `custom-slider(min=${minimum}, max=${maximum}, markers="none", step=1)` - the min is specified as the value stored in the "minimum" field in the form design, and the max is specified as the value stored in the "maximum" field.

**Please note:** the _step_ parameter is related to the field type in your form definition. Integer fields should have integer values for _min_, _max_ and _step_. Decimal fields should have a decimal _step_ value.

## Using the field plug-in on a device

For the user of your form, using the slider-label field plug-in will simply see a slider on the screen.

As mentioned above, the number of markers and labels is determined by the _step_ value. If the step is very small for a range, the markers and labels may be too close and not display properly depending on the screen size of the device. Do take some time to test the display of labels and markers on your data collection device to make sure they display as expected.

**Please note:** The default value for the slider is null, so the slider must be moved at least once to record a value otherwise this will be null
