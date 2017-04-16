# Metering();

The function makes it possible to measure the speed of code sections execution or any other calculations based on the computation of the arithmetic mean.

## How to use

`var metering = new $Metering();`

## Methods

`metering.create();`

Initiating and creating an example Metering. Returns true or false.

`metering.destroy();`

Unloading and clearing memory after using Metering. Returns true or false.

`metering.add(Number);`

Adding some number into calculating array. Returns integer ordinal number of current element.

`metering.count();`

Returns quantity of array elements, integer number.

`metering.cast();`

Returns average value of array elements, float number.

## Sample

    var metering = new $Metering();
    var temp = new Array(), dateA;
    metering.create();

    for (var i = 0; i < 1000; i++) {
      dateA = performance.now();
      temp.push(Math.sqrt(i + 1));
      metering.add(performance.now() - dateA);
    }

    document.querySelector("#span1").innerHTML = metering.cast();
    metering.destroy();