

# Sensor Fusion and Target Tracking - Detailed Overview

This project demonstrates the fundamental principles and implementation of multi-sensor fusion and target tracking, as used in autonomous vehicles and advanced driver-assistance systems (ADAS). The code provides a minimal, educational example of how to combine data from multiple sensors (such as radar and camera), associate detected objects, and track them over time using Kalman filtering.

---

## Theoretical Background

### 1. Sensor Fusion

Sensor fusion is the process of combining information from multiple sensors to obtain a more accurate, reliable, and comprehensive understanding of the environment than could be achieved by using a single sensor alone. In the context of autonomous vehicles, sensor fusion helps overcome the limitations of individual sensors (e.g., radar's poor angular resolution or camera's sensitivity to lighting) by leveraging their complementary strengths.

#### Types of Sensor Fusion
- **Low-level (raw data) fusion:** Combines raw sensor measurements directly.
- **Feature-level fusion:** Combines features extracted from sensor data.
- **Decision-level fusion:** Combines decisions or object lists from each sensor.

This project focuses on decision-level fusion, where each sensor provides a list of detected objects, and these lists are combined and tracked.

### 2. Object Association (Data Association)

When multiple sensors detect objects, it is necessary to determine which detections from different sensors correspond to the same real-world object. This is known as the data association problem.

#### Mahalanobis Distance
To associate objects, the Mahalanobis distance is used as a statistical measure of similarity between the state vectors (e.g., position and velocity) of objects detected by different sensors. The Mahalanobis distance accounts for the covariance (uncertainty) in the measurements, making it more robust than simple Euclidean distance.

#### Assignment Algorithm
Once the cost matrix (pairwise Mahalanobis distances) is computed, an assignment algorithm (such as the Hungarian algorithm) is used to find the optimal matching between sensor detections and tracked objects, minimizing the total association cost.

### 3. Target Tracking with Kalman Filter

After associating measurements, the state of each tracked object is updated using a Kalman filter. The Kalman filter is an optimal recursive estimator for linear systems with Gaussian noise. It predicts the future state of an object and corrects this prediction using new measurements, accounting for both process and measurement uncertainties.

#### Kalman Filter Steps
1. **Prediction:** Estimate the object's next state based on a motion model.
2. **Update (Correction):** Incorporate new sensor measurements to refine the estimate.

This process is repeated for each time step, allowing the system to track objects even when some measurements are missing or noisy.

---

## Project Workflow

1. **Sensor Data Simulation:**
    - The demo simulates sensor detections for multiple objects as if coming from different sensors (e.g., radar, camera).
2. **Object List Creation:**
    - Each sensor's detections are represented as object lists with state vectors (position, velocity, etc.).
3. **Temporal and Spatial Alignment:**
    - Sensor data is aligned in time and space to a common reference frame.
4. **Data Association:**
    - The Mahalanobis distance is computed between tracked objects and new detections.
    - The Hungarian algorithm is used to associate detections to tracks.
5. **Tracking:**
    - The Kalman filter updates the state of each track using associated measurements.
    - Tracks are managed (created, updated, or deleted) based on association results and object existence probability.

---

## How to Run

1. Make sure you have Python 3.6+ installed.
2. Install required Python packages:
    ```
    pip install numpy scipy scikit-learn matplotlib
    ```
3. Run the demo:
    ```
    python simulator/demo.py
    ```

You should see printed output showing the state of tracked objects over time, demonstrating the fusion and tracking process.

---


## Project Structure

### Python Files
- `objectClasses.py`: Defines object and object list classes, encapsulating state vectors and uncertainties.
- `objectAssociation.py`: Implements Mahalanobis distance calculation and assignment algorithms for data association.
- `helper_functions.py`: Contains Kalman filter update logic and utility functions for alignment and filtering.
- `trackManagement.py`: Manages the lifecycle of tracks (creation, update, deletion).
- `simulator/demo.py`: Main entry point for running the sensor fusion and tracking demo.
- `matlabDemo.py`: Alternative entry point for running the pipeline (optional).

### MATLAB Files
- `SF_Synthetic_Main.m`: Main MATLAB script to set up and run a synthetic multi-object tracking scenario using radar and vision detections. Handles scenario generation, sensor configuration, and overall simulation flow.
- `visualizeTracks.m`: Visualizes the tracks of all actors and state estimations for comparison, showing both ground truth and estimated positions over time.
- `TrackManagement.m`: Implements track management logic, including track confirmation, deletion, and assignment of unique IDs to confirmed tracks.
- `SensorsConfig.m`: Configures radar and vision sensors on the simulated vehicle, replicating real-world sensor layouts (e.g., Mercedes Benz Bertha).
- `PerfomanceCalculation.m`: Calculates performance indices for the tracker, such as the number of actors/tracks in the scene, mean distance between tracks and ground truth, and ghost actors.
- `KF_Predict.m`: Implements the prediction (time update) step of the Kalman filter for object state estimation.
- `KF_Correct.m`: Implements the correction (measurement update) step of the Kalman filter.
- `GetLanesWPs.m`: Generates waypoints for each lane from a saved road scenario, used for path planning in the simulation.
- `FetchMeasurements.m`: Extracts and formats measurements from sensor detections for use in the Kalman filter.
- `DataAssoc.m`: Associates tracks to measurements using the Hungarian algorithm and Mahalanobis distance, forming the core of the data association process.
- `ClusterDetections.m`: Clusters detections from various sensors based on vehicle dimensions, modifying measurement noise to represent the entire vehicle.
- `simulator/Str_Road_Designer.m`: Generates a driving scenario and sensor detections using MATLAB's Automated Driving Toolbox, used for creating synthetic data.
- `simulator/prepare_python_mat.m`: Prepares and saves MATLAB-generated sensor data in a format readable by Python, enabling interoperability between MATLAB and Python components.

