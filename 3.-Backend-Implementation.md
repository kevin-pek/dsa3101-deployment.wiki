## Contents
1. [Demand Forecasting Model](one)
2. [Schedule Optimization](two)
3. [Database](three)
4. [Unit Testing](four)
5. [Containerization](five)

## <a id="one"></a> Demand Forecasting Model
We use Autoregressive Integrated Moving Average (ARIMA) for our demand forecasting model. 

**ARIMA Model:**
ARIMA is favored for its effectiveness with stationary data and its capability to capture trends and patterns over time. It is particularly suitable when the data does not exhibit significant seasonal variations. With 3 components, autoregression, differencing and moving average, ARIMA is able to model a wide range of time series data effectively.

**Other Potential Models:**
1. **Exponential Smoothing**:
Exponential smoothing techniques, such as Single Exponential Smoothing (SES) or Double Exponential Smoothing (DES), are widely used for their simplicity and ease of implementation. However, they may struggle with capturing complex patterns present in demand data, especially when the data exhibits non-linear behavior or sudden changes.For example, SES assigns exponentially decreasing weights to past observations, making recent data more influential in the forecast, which might not be the case for this project. DES extends SES by incorporating a trend component, which can be useful for capturing gradual changes in demand over time.

2. **Machine Learning Algorithms**:
Neural networks, Support Vector Machines (SVM), and Random Forests are examples of machine learning models used for demand forecasting. However, they often require large amounts of training data and complex hyperparameter tuning. For example, Neural networks, such as Long Short-Term Memory (LSTM) networks, can learn complex temporal dependencies in demand data. SVMs, on the other hand, are effective in capturing nonlinear relationships and can handle high-dimensional data with ease.


The choice of ARIMA was made considering Singapore's consistent monthly tourism numbers, which suggest a lack of significant seasonal patterns in demand. However, it's essential to note that ARIMA is not without limitations. It assumes linear relationships and may struggle with highly volatile or irregular data. Therefore, ongoing evaluation and refinement of the ARIMA model are necessary, including the use of metrics like Root Mean Squared Error (RMSE) or Mean Absolute Error (MAE) for performance assessment.

## <a id="two"></a> Schedule Optimization
We model the problem after Integer Linear Programming (ILP). Following this, we use Python library PuLP and COIN-OR Branch-and-Cut (CBC) solver to solve the problem for an optimal solution. 

The choice of an ILP approach for staff optimization was made due to its ability to handle complex constraints and preferences effectively. Unlike simpler methods such as heuristics or greedy algorithms, which may overlook nuanced scheduling requirements, ILP allows for precise modeling of constraints like maximum working hours, skill requirements, and shift preferences. This granularity ensures that the generated schedules not only meet operational needs but also consider individual employee preferences and legal constraints, leading to fairer and more efficient staffing solutions. Additionally, ILP's optimization capabilities enable it to find near-optimal solutions within reasonable time frames, making it suitable for real-time scheduling applications where accuracy and timeliness are crucial.

Given that the problem is a relatively straightforward integer linear programming (ILP) one, the [CBC](https://github.com/coin-or/Cbc) (Coin-or Branch and Cut) solver emerges as an optimal choice. Its efficiency in handling large-scale ILP problems, open-source nature allowing for community contributions and customizations, flexibility in problem formulation and solution strategies, seamless integration with modeling languages like PuLP and Pyomo, and proven reliability across various domains make CBC a preferred solver. These attributes collectively ensure that the ILP model is efficiently solved, providing optimal or near-optimal solutions within reasonable computational timeframes, which is crucial for addressing staffing optimization challenges effectively.

This [article](https://www.mckinsey.com/capabilities/operations/our-insights/smart-scheduling-how-to-solve-workforce-planning-challenges-with-ai) written by McKinsey sheds some light on the importance of effective scheduling for workforce. 

Medium possess tons of great ideas and we have referenced some writings in helping in this algorithm creation. Some articles include
1. [Mixed Integer Linear Programming by Gaza](https://medium.com/@gazalashaikh999/mixed-integer-programming-cfe0c196e875): Provides a good demonstration of how PuLP is being used
2. [Staff Scheduling with Python by Khuyen Tran](https://towardsdatascience.com/how-to-solve-a-staff-scheduling-problem-with-python-63ae50435ba4): Referenced Article to minimize overall staffing numbers
3. [Modeling and optimization of a weekly workforce with Python and Pyomo by Christian Carballo Lozano](https://towardsdatascience.com/modeling-and-optimization-of-a-weekly-workforce-with-python-and-pyomo-29484ba065bb): Drawn 
inspiration from this piece of writing during initial stages of framing the problem. We have exploring implementing Pyomo, however eventually decided to switch to PuLP it better fits our use case with its lightweight functionalities and built-in dependencies

## <a id="three"></a> Database
We opted for MySQL due to our structured data and clear table relationships, facilitating efficient data management. MySQL's reliability and scalability make it suitable for our application.

Alternatives:
PostgreSQL: Offers similar features to MySQL but with additional functionalities like JSONB support.
SQLite: Suitable for smaller projects due to its lightweight nature and file-based database structure.
MongoDB: Ideal for unstructured or semi-structured data with its document-oriented database design.

Database User Interface:
User Interfaces can be set up as an additional service by including it in `docker-compose.yml`
Some examples: Adminer, phpMyAdmin, DBeaver

## <a id="Four"></a> Unit Testing
Pytest is a powerful and versatile Python testing framework. It simplifies the process of writing and running tests, helping ensure your code functions correctly.

With pytest, we conducted a series of unit tests to evaluate various functionalities of an employee scheduling and demand forecasting system. The tests include creating a test client fixture for HTTP requests, testing endpoints for retrieving, updating, and deleting employee data, testing wage retrieval functionality, storing demand forecast data, and retrieving past demand data. Additionally, the tests assert the expected HTTP status codes and response messages, verify the structure and content of returned data from API endpoints, and perform data manipulation checks such as formatting dates and clearing stored data after testing.

## <a id="Five"></a> Containerization
1. flask-app:
* Built from the source code in the `src` directory using a `Dockerfile`.
* Linked to the mysql-db service for database operations.
* Port 5001 on the host machine is mapped to port 5000 inside the Flask app container for accessing the application.
* Source code and data directories are mounted as volumes inside the container to ensure code persistence and access to data files.
2. mysql-db:
* Utilizes MySQL version 8.0.
* Sets the root password.
* Mounts custom configuration files and data directories for MySQL operations.
* Enables local infile for file import functionality.
* Defines a volume named mysql-data for persisting MySQL data.