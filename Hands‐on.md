If you prefer to modify the code directly instead of using the executable, you can clone the repository and make changes to the code as needed:
## PlugIn Preparation

To begin utilizing the CDAB Simple Plugin for benchmark testing, start by cloning the repository to your local environment or directly download the Zip folder. Execute the following command in your terminal or command line interface:

```
git clone https://github.com/Virginia555/cdse-simpleplugin.git
```
## Environment Setup

Before launching the plugin, ensure your environment is correctly prepared by installing all necessary Python packages, Docker, and other dependencies. Install the Python packages using the command below:

```
pip install -r requirements.txt
```
Docker must also be installed and operational on your system. Refer to the [official Docker documentation](https://docs.docker.com/desktop/install/windows-install/) for installation guidelines.

## Running the Plugin
To run the Flask application and access the web-based interface of the plugin, execute this command on the CLI or in the prompt:
```
python app.py
```
This command initiates a local web server. To access the plugin interface, simply click on the link 'Running on [http://127.0.0.1:5000/](http://127.0.0.1:5000/)' in your web browser to view the test output correctly. 

## Using the Plugin
The plugin's web interface offers an intuitive method for selecting and executing specific Test Scenarios against the chosen data provider:

1. Open the web interface in your browser.
1. Click on the Start Button.
1. Write the name of the Docker container: `testsite-1`. If you don't have one the script automatically creates one for you with this name.
2. Choose the Test Scenarios and data providers for benchmarking.
3. Click on the "Run Tests" button to initiate the benchmarking process.
The selected test scenarios will be executed, and upon completion, the results will be displayed within the interface.

## Publishing Results

If you have selected to run the Test Scenario,a button labeled `Publish your results` will appear. This button allows you to publish the results of the test for comparison with others from different days and locations.

Once you click on `Publish your results`, you'll be prompted to input the Location,Company and Date. The rest of the process will be automated. 
The metrics for TS01 of TC101 for the single download will be submitted to a [Google Sheet](https://docs.google.com/spreadsheets/d/1kPkhk67xB-buh6V4EsR9-M2-cub_SreJ56ivTYjCRgk/edit#gid=0). This Google Sheet will automatically populate with the submitted data once you click on 'Submit' at the end of the metrics.

You can view this Google Sheet through the provided link or by clicking on 'History' on the first page.
Upon publishing the results, users are presented with a comprehensive graph that visualizes key performance metrics such as average response time and error rates. This visual representation helps in quickly assessing the performance trends and anomalies.

Additionally, an interactive map displays the global distribution of users who have run the tests, highlighting the geographical spread and localized performance metrics. This feature not only adds a visual layer to the data but also helps in understanding the global usability of the plugin.


[For further details](https://github.com/Virginia555/cdseesa-Plugin/wiki/More-in-details)