Step Counter:

The below screen shows the output of the step counter:

![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Mobile%20ICP%204/Pedometer%20-%20Output.png)
 

The following code snippets were accordingly written in the MainActivity.java file
// TODO: 1. Get an instance of the SensorManager and assign it to the variable 'sensorManager'
//Also get an instance of approriate sensor and assign it the variable 'sensor'
sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
sensor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

//TODO: 2. Create an instance of StepDetector &assign it to variable 'simpleStepDetector' and register a listener on it

simpleStepDetector = new StepDetector();
simpleStepDetector.registerListener(this);
//TODO: 3. Get the views from the activity_main.xml and assign to variables 'TvSteps','BtnStart','BtnStop' variables suitably

TvSteps = findViewById(R.id.TvSteps);
BtnStart = findViewById(R.id.btn_start);
BtnStop = findViewById(R.id.btn_stop);

Conclusion:
The steps taken were accurately measured by the app