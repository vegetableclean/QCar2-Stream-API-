# QCar2 Stream API Example  

This project demonstrates how to use the **Quanser Stream API** to enable communication between different scripts running on the QCar2 platform.  
The examples are located in:  Documents\Quanser\5_research\pal_utilities\stream


---

## Overview  

The **Stream API** allows two scripts to exchange information using a network protocol such as TCP/IP.  
This is useful when separate applications (e.g., YOLO detection and vehicle control) need to coordinate actions.  

### Example Use Case  
- **YOLO Script**: Detects stop signs in the environment.  
- **Vehicle Control Script**: Controls the QCar2 throttle and movement.  
- **Communication**: When YOLO detects a stop sign, it sends a small piece of information (e.g., a Boolean flag) to the vehicle control script, which then sets the throttle command to 0, stopping the QCar2.  

---

## Components  

1. **Vehicle Control Script**  
   - Receives commands from the YOLO script.  
   - Executes throttle/brake control on the QCar2.  

2. **YOLO Script**  
   - Runs object detection (e.g., stop signs).  
   - Sends control signals to the vehicle control script through the Stream API.  

3. **DepthNet (Optional)**  
   - Estimates pixel-wise depth from RGB images.  
   - In this example, it was used with all four CSI cameras to showcase the QCar2’s onboard processing capabilities.  
   - *Note: DepthNet does not directly influence the vehicle’s behavior in this demo.*  

---

## How It Works  

1. Run the **vehicle control script** to listen for input from YOLO.  
2. Run the **YOLO script** to detect stop signs.  
3. When YOLO detects a stop sign:  
   - It sends a signal (e.g., `True`/`False`) to the vehicle control script.  
   - The vehicle control script applies a **0 throttle command**, stopping the QCar2.  

---

## Key Takeaways  

- The **Stream API** enables simple yet powerful communication between independent processes.  
- YOLO handles perception (object detection).  
- Vehicle control ensures safe operation (e.g., stopping when required).  
- DepthNet can be used for advanced perception tasks but was not directly integrated into control in this example.  

---

## Requirements  

- Quanser QCar2  
- Stream API utilities (included in: `pal_utilities\stream`)  
- Python scripts for YOLO and vehicle control  
- (Optional) DepthNet model for depth estimation  

---

## Next Steps  

- Customize the YOLO script to detect additional objects (e.g., traffic lights, pedestrians).  
- Expand vehicle control logic for more complex maneuvers.  
- Integrate DepthNet outputs into decision-making for enhanced autonomy.  
