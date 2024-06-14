## Repository Structure 
The repository consists of several essential files:
updating configuration files, and compiling the results into an HTML format.
- `app.py`: This is the Flask application that serves the web-based interface for running tests and displaying results.
- `functions.py`: Contains the logic for executing the benchmark tests, including managing Docker.All commands required to run the Test Suite are consolidated within this single script, providing comprehensive functionality for managing and executing the tests.
- `config.yaml`: A configuration file in YAML format, which stores various settings and credentials required for executing the test scenarios,downloaded from the CDAB Test Suite.
- `index.html`: It builds the framework for an interactive web page featuring a form for executing tests, choosing test scenarios and providers, and initializing the tests. It provides users with a user-friendly interface for managing test execution and monitoring, including visual feedback through an appropriate message during the testing process.
- `metrics_form.html`: This is an HTML code for a metrics form page. It includes form elements for collecting metrics data, such as location, company, date, average response time, peak response time, error rate, average concurrency, and peak concurrency. 
- `hisotry.html`: This HTML code defines a webpage to display Test Case results. It includes a table structure to present data such as location, company, date, and various metrics.

In summary, the 2 scripts automate the process of running tests within a Docker container, capturing the test results in JSON files. These results are then presented in HTML format for easier analysis. Additionally, a web application is created using Flask, enabling users to run tests through a form, view the test results, and automatically redirect to the results page after test execution. The results are displayed in a table format, either on a Google Sheet or directly within the web-based application.
The other files in the project support these main scripts by providing configuration settings, HTML templates, static assets, and auxiliary functionalities.

## Running the Plugin
When running the command `python app.py` your console will output something similar to:
```
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
127.0.0.1 - - [04/Apr/2024 10:18:22] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/css/main.css HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/jquery.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/browser.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/css/fontawesome-all.min.css HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/breakpoints.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/util.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/main.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/jquery.dropotron.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/jquery.scrolly.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/jquery.scrollex.min.js HTTP/1.1" 200 -
127.0.0.1 - - [04/Apr/2024 10:18:23] "GET /static/js/myFunc.js HTTP/1.1" 200 -
Docker is running.
Container testsite-1 already exists. Continuing without creating a new one.

Executing TS01 on cdse...

Copying results for TS01 from cdse...

HTML results are saved to static\combined_test_results.html


```
## Viewing Results

The outcome of the benchmark tests can be viewed directly through the web interface. Detailed results are also available locally presenting a JSON file, which can be visualized to show detailed metrics from the tests conducted.

The output of the web interface shall display something like this for example the Test Case 101 (**TC101**) of the Test Scenario 1 (**TS01**): 

![image](https://github.com/Virginia555/cdab-simpleplugin/assets/127101224/e7ae4998-ed02-4d09-b5a4-5c967650d6c6)

## Publishing Test Results

After opening the Test Case results table, you'll find a button labeled 'Publish your results'. Clicking this button allows us to publish the results for TC101, chosen for simplicity.

## How to Publish Results

1. Click on the 'Publish your results' button.
2. A new page, `metrics_form.html`, will open.
3. On this page, you'll find a form to fill out with metrics. You only need to enter the location from which you are running the tests, the company you work for, and the date. All other metrics will auto-fill to speed up the process.
4. After completing the form, click on 'Submit'.
5. Once submitted, the data will be sent to a [Google Sheet](https://docs.google.com/spreadsheets/d/1kPkhk67xB-buh6V4EsR9-M2-cub_SreJ56ivTYjCRgk/edit#gid=0).

## Viewing Results

To view the results of others who have used the plugin:

1. Return to the main homepage by clicking the 'Homepage' button.
2. Click on 'History'.
3. This will open another HTML page displaying a table containing all the results from the Google Sheet, a graph and an interactive map.

By following these steps, you can easily publish and view test results using the plugin.



Thank you for using the CDAB Simple Plugin. We look forward to your contributions and feedback to improve this tool further.


