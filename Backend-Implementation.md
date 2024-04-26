## Contents
1. [Demand Forecasting Model](one)
2. [Schedule Optimization](two)
3. [Unit Testing](three)
4. [Containerization](four)

## <a id="one"></a> Demand Forecasting Model
We use Autoregressive Integrated Moving Average (ARIMA) for our demand forecasting model. 

Compared to other models that could have been used for demand forecasting, ARIMA stands out for its effectiveness with stationary data and its ability to capture trends and patterns over time. Other potential models, such as exponential smoothing or machine learning algorithms like neural networks, may also be considered. Exponential smoothing is known for its simplicity and ease of implementation but may struggle with capturing complex patterns present in demand data. On the other hand, machine learning algorithms like neural networks can handle nonlinear relationships and intricate patterns, but they often require large amounts of training data and complex hyperparameter tuning.

The choice of ARIMA was made considering Singapore's consistent monthly tourism numbers, which suggest a lack of significant seasonal patterns in demand. However, it's essential to note that ARIMA is not without limitations. It assumes linear relationships and may struggle with highly volatile or irregular data. Therefore, ongoing evaluation and refinement of the ARIMA model are necessary, including the use of metrics like Root Mean Squared Error (RMSE) or Mean Absolute Error (MAE) for performance assessment.
## <a id="two"></a> Schedule Optimization
We model the problem after Integer Linear Programming (ILP). Following this, we use Python library PuLP and COIN-OR Branch-and-Cut (CBC) solver to solve the problem for an optimal solution. 

The choice of an ILP approach for staff optimization was made due to its ability to handle complex constraints and preferences effectively. Unlike simpler methods such as heuristics or greedy algorithms, which may overlook nuanced scheduling requirements, ILP allows for precise modeling of constraints like maximum working hours, skill requirements, and shift preferences. This granularity ensures that the generated schedules not only meet operational needs but also consider individual employee preferences and legal constraints, leading to fairer and more efficient staffing solutions. Additionally, ILP's optimization capabilities enable it to find near-optimal solutions within reasonable time frames, making it suitable for real-time scheduling applications where accuracy and timeliness are crucial.

Given that the problem is a relatively straightforward integer linear programming (ILP) one, the CBC (Coin-or Branch and Cut) solver emerges as an optimal choice. Its efficiency in handling large-scale ILP problems, open-source nature allowing for community contributions and customizations, flexibility in problem formulation and solution strategies, seamless integration with modeling languages like PuLP and Pyomo, and proven reliability across various domains make CBC a preferred solver. These attributes collectively ensure that the ILP model is efficiently solved, providing optimal or near-optimal solutions within reasonable computational timeframes, which is crucial for addressing staffing optimization challenges effectively.


## <a id="three"></a> Unit Testing
Pytest is a powerful and versatile Python testing framework. It simplifies the process of writing and running tests, helping ensure your code functions correctly.

With pytest, we conducted a series of unit tests to evaluate various functionalities of an employee scheduling and demand forecasting system. The tests include creating a test client fixture for HTTP requests, testing endpoints for retrieving, updating, and deleting employee data, testing wage retrieval functionality, storing demand forecast data, and retrieving past demand data. Additionally, the tests assert the expected HTTP status codes and response messages, verify the structure and content of returned data from API endpoints, and perform data manipulation checks such as formatting dates and clearing stored data after testing.

## <a id="Four"></a> Containerization
Docker Compose configuration defines two services: `flask-app` for the backend Flask application and `mysql-db` for MySQL database. The "flask-app" service is built from the source code in the "src" directory using a `Dockerfile`. It is linked to the `mysql-db` service for database operations. Port 5001 on the host machine is mapped to port 5000 inside the Flask app container for accessing the application. Source code and data directories are mounted as volumes inside the containers to ensure code persistence and access to data files. The `mysql-db` service uses MySQL version 8.0, sets the root password, and mounts custom configuration files and data directories for MySQL operations. Additionally, it enables local infile for file import functionality. The volumes section defines a volume named `mysql-data` for persisting MySQL data.