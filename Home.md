#Business Logic Service
Business Logic Service implements all the logics and get requests that are used in this application. This layer receives requests from the UI layer and it gets data from the storage layer and processes it to send results back. It is responsible for checking if the goals are hit by the user and for getting the details from the storage (database).

WSDL Location: https://sde-bl.herokuapp.com/ws/bl?wsdl

##Methods
* public String readGoalStatus(Person person, String measureType);
* public String readSteps(Person person, int days);
* public String updateIdealWeight(Person person);
* public String readBigWeightChange(Person person);
* public String readMeasureReminder(Person person);
* public String readGoalReminder(Person person);