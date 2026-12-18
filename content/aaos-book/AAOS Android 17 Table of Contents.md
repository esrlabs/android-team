# Android Automotive OS 17: Platform Architecture, Configuration, and System Components

**Target audience:** Android platform engineers, AAOS integrators, system architects, BSP developers, and automotive software engineers.  
**Target baseline:** Android 17 R1/R2, using public AOSP source code.  
**Scope:** Automotive-specific device configuration, framework extensions, services, HALs, native components, applications, security, and platform integration.

> This is a proposed, source-informed table of contents. Feature availability in Android 17 R1 and R2 must be verified against fixed release revisions; the moving `main` branch is not a release baseline.

## Part I. AAOS Architecture and Source Code Organization

### Chapter 1. Introduction to Android Automotive OS
1.1. Android Automotive OS versus standard Android  
1.2. AAOS versus Android Auto  
1.3. Automotive-specific platform requirements  
1.4. AAOS architecture and major subsystems  
1.5. Android 17 automotive platform evolution  
1.6. Automotive feature availability and versioning  
1.7. AAOS integration responsibilities: Google, SoC vendors, Tier 1 suppliers, and OEMs

### Chapter 2. Android 17 AAOS Source Code Organization
2.1. AOSP superproject and repository structure  
2.2. Automotive-specific repositories  
2.3. `packages/services/Car`  
2.4. `packages/apps/Car`  
2.5. `device/generic/car`  
2.6. `hardware/interfaces/automotive`  
2.7. `frameworks/hardware/interfaces/automotive`  
2.8. `frameworks/opt/car`  
2.9. Automotive components in `frameworks/base`  
2.10. Automotive components in `frameworks/av`  
2.11. Automotive native services and libraries  
2.12. Automotive-related test repositories  
2.13. Android 17 release branches and source-code versioning

### Chapter 3. AAOS System Architecture
3.1. Android platform architecture in an automotive environment  
3.2. Automotive framework extensions  
3.3. CarService architecture  
3.4. Car API architecture  
3.5. Vehicle HAL architecture  
3.6. Automotive native services  
3.7. Automotive system applications  
3.8. Binder and AIDL communication  
3.9. Automotive service initialization and lifecycle  
3.10. System partitioning and automotive components  
3.11. Automotive APEX modules and updatable components

## Part II. Automotive Device and Product Configuration

### Chapter 4. AAOS Product Definition and Build Configuration
4.1. Automotive product inheritance  
4.2. `device/generic/car` reference configurations  
4.3. Automotive product makefiles  
4.4. `PRODUCT_PACKAGES` and automotive modules  
4.5. `PRODUCT_COPY_FILES` and automotive configuration files  
4.6. `PRODUCT_SYSTEM_PROPERTIES` and vendor properties  
4.7. `PRODUCT_PACKAGE_OVERLAYS`  
4.8. `PRODUCT_ENFORCE_RRO_TARGETS`  
4.9. Automotive Soong modules and build dependencies  
4.10. Automotive-specific system features  
4.11. Product variants and build targets  
4.12. Automotive product customization strategies

### Chapter 5. Automotive Resource Configuration and Overlays
5.1. Framework resource configuration for AAOS  
5.2. CarService resource configuration  
5.3. Car framework resources  
5.4. Automotive application resources  
5.5. Build-time resource overlays  
5.6. Runtime Resource Overlays (RRO)  
5.7. Automotive overlayable resources  
5.8. Overlay priority and partition precedence  
5.9. Vendor, product, and system_ext overlays  
5.10. Overlay configuration and validation  
5.11. Limitations of automotive RRO customization

### Chapter 6. Automotive System Properties and Feature Configuration
6.1. Automotive system properties  
6.2. Automotive build properties  
6.3. Feature declarations and permissions XML  
6.4. CarService feature configuration  
6.5. Automotive feature enablement and disabling  
6.6. Automotive configuration persistence  
6.7. Automotive system flags and feature flags  
6.8. Runtime feature discovery  
6.9. Configuration compatibility across Android releases

### Chapter 7. Automotive System Initialization
7.1. AAOS boot sequence  
7.2. Automotive init configuration  
7.3. Native automotive service startup  
7.4. CarService initialization  
7.5. CarServiceHelper integration  
7.6. Automotive SystemServer extensions  
7.7. Automotive user initialization  
7.8. Vehicle HAL connection establishment  
7.9. Automotive boot-completion handling  
7.10. Startup dependencies and failure recovery

## Part III. Automotive Hardware Abstraction and Vehicle Integration

### Chapter 8. Vehicle Hardware Abstraction Layer (VHAL)
8.1. VHAL architecture  
8.2. AIDL Vehicle HAL interfaces  
8.3. Vehicle HAL service implementation  
8.4. Vehicle property definitions  
8.5. Vehicle property types and access modes  
8.6. Vehicle property areas and zones  
8.7. Vehicle property configuration  
8.8. Vehicle property subscriptions  
8.9. Vehicle property events  
8.10. Vehicle property permissions  
8.11. Vendor-specific vehicle properties  
8.12. VHAL reference implementations  
8.13. VHAL integration with automotive ECUs  
8.14. VHAL error handling and reconnection  
8.15. VHAL testing and debugging

### Chapter 9. Car Property Framework
9.1. `CarPropertyManager`  
9.2. `CarPropertyService`  
9.3. Vehicle property IDs  
9.4. Property access and permissions  
9.5. Property subscription management  
9.6. Property value conversion  
9.7. Property change notifications  
9.8. HVAC properties  
9.9. Powertrain and vehicle-state properties  
9.10. Vehicle diagnostic properties  
9.11. Property access restrictions  
9.12. Car Property API versioning

### Chapter 10. Automotive Input Architecture
10.1. Automotive input devices  
10.2. `CarInputService`  
10.3. Steering wheel controls  
10.4. Rotary controllers  
10.5. Hardware key events  
10.6. Custom automotive input events  
10.7. Input routing between displays  
10.8. Input capture and dispatching  
10.9. Automotive touch input  
10.10. Input device configuration  
10.11. Input integration with SystemUI  
10.12. Automotive input testing

### Chapter 11. Automotive Sensors and Camera Integration
11.1. Automotive sensor architecture  
11.2. Vehicle sensors versus Android sensors  
11.3. Occupant awareness interfaces  
11.4. `CarOccupantAwarenessManager`  
11.5. Exterior View System (EVS)  
11.6. EVS HAL interfaces  
11.7. `CarEvsManager`  
11.8. Camera access and ownership  
11.9. Rear-view and surround-view integration  
11.10. Camera startup and availability  
11.11. Camera integration with safety displays  
11.12. Automotive camera permissions and security

## Part IV. Car Framework and System Services

### Chapter 12. CarService Architecture
12.1. CarService application structure  
12.2. `ICar` Binder interface  
12.3. `CarServiceImpl`  
12.4. CarService lifecycle  
12.5. Service registration and discovery  
12.6. CarService feature management  
12.7. CarService permissions  
12.8. CarService threading model  
12.9. CarService dependencies  
12.10. CarService error handling  
12.11. CarService debugging interfaces

### Chapter 13. Android Car API
13.1. `android.car` framework  
13.2. `Car` API entry point  
13.3. Car manager architecture  
13.4. Car API connection management  
13.5. Car API permissions  
13.6. Public, system, and privileged APIs  
13.7. Car API compatibility and versioning  
13.8. Car API AIDL interfaces  
13.9. Car API extensions  
13.10. Automotive SDK integration

### Chapter 14. Automotive User Management
14.1. Automotive multi-user architecture  
14.2. `CarUserService`  
14.3. `CarUserManager`  
14.4. System user and foreground user  
14.5. Headless system user mode  
14.6. User creation and removal  
14.7. User switching  
14.8. User lifecycle events  
14.9. Guest users  
14.10. User identification and authentication  
14.11. User assignment to occupant zones  
14.12. Automotive user restrictions  
14.13. User data isolation

### Chapter 15. Automotive Power Management
15.1. Automotive power architecture  
15.2. `CarPowerManagementService`  
15.3. `CarPowerManager`  
15.4. Vehicle power states  
15.5. Power-state transitions  
15.6. Suspend-to-RAM  
15.7. Hibernation  
15.8. Shutdown and reboot  
15.9. Garage Mode  
15.10. Power policy management  
15.11. Power policy components  
15.12. Power policy groups  
15.13. Vehicle power-state integration  
15.14. Remote wake-up and remote access  
15.15. Emergency shutdown handling  
15.16. Power management debugging

### Chapter 16. Automotive Driving State and UX Restrictions
16.1. Automotive driving-state architecture  
16.2. `CarDrivingStateService`  
16.3. `CarDrivingStateManager`  
16.4. Vehicle motion and driving-state detection  
16.5. `CarUxRestrictionsManagerService`  
16.6. `CarUxRestrictionsManager`  
16.7. UX restriction configuration  
16.8. Distraction optimization  
16.9. Per-display UX restrictions  
16.10. Driver versus passenger restrictions  
16.11. UX restriction enforcement  
16.12. Driving-state testing

### Chapter 17. Automotive Occupant Zones
17.1. Occupant zone architecture  
17.2. `CarOccupantZoneService`  
17.3. `CarOccupantZoneManager`  
17.4. Occupant zone configuration  
17.5. Display-to-zone assignment  
17.6. User-to-zone assignment  
17.7. Driver and passenger zones  
17.8. Occupant zone permissions  
17.9. Occupant zone lifecycle  
17.10. Occupant zone integration with multi-display

### Chapter 18. Automotive Media and Application Focus
18.1. `CarMediaService`  
18.2. `CarMediaManager`  
18.3. Automotive media sources  
18.4. Media source selection  
18.5. Media playback management  
18.6. `CarAppFocusManager`  
18.7. Application focus ownership  
18.8. Navigation application focus  
18.9. Voice application focus  
18.10. Media integration with automotive audio

### Chapter 19. Additional Car Framework Services
19.1. `CarNightService`  
19.2. `CarLocationService`  
19.3. `CarProjectionService`  
19.4. `CarBluetoothService` and Bluetooth integration  
19.5. `CarDiagnosticService`  
19.6. `CarBugreportManagerService`  
19.7. `CarStorageMonitoringService`  
19.8. `CarRemoteAccessService`  
19.9. `CarTelemetryService`  
19.10. `CarWatchdogService`  
19.11. `CarVmsService`  
19.12. `CarOemProxyService` and OEM extensions  
19.13. Automotive Wi-Fi integration  
19.14. Automotive system activity monitoring

## Part V. Automotive Audio, Display, and Cockpit Architecture

### Chapter 20. Automotive Audio Architecture
20.1. Automotive audio framework  
20.2. `CarAudioService`  
20.3. `CarAudioManager`  
20.4. Audio zones  
20.5. Audio contexts  
20.6. Audio routing  
20.7. Audio focus  
20.8. Audio focus interactions  
20.9. Audio ducking  
20.10. Volume groups  
20.11. Audio gain management  
20.12. Audio Control HAL  
20.13. Dynamic audio routing  
20.14. Audio mirroring  
20.15. Occupant-specific audio  
20.16. Automotive audio configuration XML  
20.17. Audio policy integration  
20.18. Automotive audio debugging

### Chapter 21. Automotive Multi-Display Architecture
21.1. Automotive display architecture  
21.2. Physical and virtual displays  
21.3. Display configuration  
21.4. Display density and resolution  
21.5. Display cutouts  
21.6. Display rotation and orientation  
21.7. Display identification and port mapping  
21.8. Display assignment to occupant zones  
21.9. Multi-user, multi-display architecture  
21.10. Display-specific application launching  
21.11. Display-specific SystemUI  
21.12. Display power management  
21.13. Display configuration overlays  
21.14. Automotive display debugging

### Chapter 22. Instrument Cluster and Driver Displays
22.1. Instrument cluster architecture  
22.2. Cluster display configuration  
22.3. `CarInstrumentClusterManager` and cluster interfaces  
22.4. Navigation state integration  
22.5. Cluster rendering architecture  
22.6. Driver information presentation  
22.7. Cluster interaction with CarService  
22.8. Cluster lifecycle and power states  
22.9. Cluster safety considerations  
22.10. Instrument cluster testing

### Chapter 23. Automotive SystemUI
23.1. CarSystemUI architecture  
23.2. Automotive status bar  
23.3. Automotive navigation bar  
23.4. System bars across displays  
23.5. Automotive notification management  
23.6. Quick controls  
23.7. HVAC controls in SystemUI  
23.8. Automotive keyguard  
23.9. User switching UI  
23.10. Automotive window management  
23.11. Automotive SystemUI resource overlays  
23.12. Automotive SystemUI extensions

### Chapter 24. Automotive Multi-Display Communication
24.1. Multi-display communication architecture  
24.2. `CarRemoteDeviceManager`  
24.3. `CarOccupantConnectionManager`  
24.4. Occupant zone discovery  
24.5. Cross-zone application communication  
24.6. Connection lifecycle  
24.7. Cross-zone permissions  
24.8. Cross-user communication restrictions  
24.9. Multi-display communication testing

## Part VI. Automotive Applications and User Experience

### Chapter 25. Automotive Launcher and Home Experience
25.1. Car Launcher architecture  
25.2. Automotive home screen  
25.3. Launcher configuration  
25.4. Application discovery  
25.5. Automotive application categories  
25.6. Task and activity launching  
25.7. Multi-display launcher behavior  
25.8. Launcher customization

### Chapter 26. Automotive Settings and Device Provisioning
26.1. Car Settings architecture  
26.2. Automotive settings categories  
26.3. Vehicle-specific settings  
26.4. User and account settings  
26.5. Display settings  
26.6. Audio settings  
26.7. Connectivity settings  
26.8. Automotive provisioning  
26.9. First-boot configuration  
26.10. Automotive Settings customization

### Chapter 27. Automotive Communication and Media Applications
27.1. Car Dialer  
27.2. Car Messenger  
27.3. Car Media  
27.4. Car Radio  
27.5. Car Calendar  
27.6. Bluetooth phone integration  
27.7. Contact synchronization  
27.8. Radio HAL integration  
27.9. Automotive media browsing  
27.10. Application permissions and restrictions

### Chapter 28. Additional Automotive Applications and Utilities
28.1. HVAC reference application  
28.2. Rotary Controller  
28.3. Automotive input methods  
28.4. Car Notification application  
28.5. Car Bug Report application  
28.6. Automotive System Updater  
28.7. Automotive user management UI  
28.8. Automotive multi-display utilities  
28.9. Automotive reference applications  
28.10. Automotive development and debugging applications

## Part VII. Automotive Connectivity, Networking, and External Systems

### Chapter 29. Automotive Bluetooth Integration
29.1. Automotive Bluetooth architecture  
29.2. Bluetooth service integration  
29.3. Phone pairing and connection management  
29.4. Hands-Free Profile  
29.5. Phone Book Access Profile  
29.6. Message Access Profile  
29.7. Bluetooth audio  
29.8. Bluetooth connection policies  
29.9. Bluetooth user isolation  
29.10. Bluetooth configuration and debugging

### Chapter 30. Automotive Networking and Connectivity
30.1. Automotive networking architecture  
30.2. Ethernet configuration  
30.3. Wi-Fi configuration  
30.4. Cellular connectivity  
30.5. Automotive network selection  
30.6. Network sharing and tethering  
30.7. Vehicle connectivity services  
30.8. Network access restrictions  
30.9. Connectivity across users and displays  
30.10. Automotive network debugging

### Chapter 31. Vehicle Communication and External ECU Integration
31.1. Vehicle network architecture  
31.2. CAN integration  
31.3. Automotive Ethernet  
31.4. Vehicle gateway architecture  
31.5. VHAL-to-ECU communication  
31.6. Vehicle signal translation  
31.7. Vehicle diagnostics integration  
31.8. SOME/IP integration  
31.9. Inter-ECU communication security  
31.10. OEM-specific vehicle interfaces

## Part VIII. Automotive Security, Reliability, and System Health

### Chapter 32. Automotive Security Architecture
32.1. AAOS security architecture  
32.2. Automotive permission model  
32.3. Signature and privileged permissions  
32.4. Car API access control  
32.5. Vehicle property security  
32.6. Automotive service isolation  
32.7. SELinux architecture for AAOS  
32.8. Automotive SELinux domains  
32.9. Vehicle HAL SELinux policies  
32.10. System, system_ext, product, and vendor policy separation  
32.11. Automotive security boundaries  
32.12. Security testing and validation

### Chapter 33. Automotive System Health and Watchdog
33.1. Automotive reliability requirements  
33.2. Car Watchdog architecture  
33.3. `CarWatchdogService`  
33.4. Native Car Watchdog components  
33.5. Process health monitoring  
33.6. Resource usage monitoring  
33.7. CPU and memory monitoring  
33.8. Storage I/O monitoring  
33.9. Process termination and recovery  
33.10. Watchdog configuration  
33.11. Watchdog diagnostics  
33.12. System health testing

### Chapter 34. Automotive Storage and Data Management
34.1. Automotive storage architecture  
34.2. Multi-user data storage  
34.3. Persistent vehicle configuration  
34.4. Automotive storage monitoring  
34.5. Storage performance requirements  
34.6. Storage wear considerations  
34.7. Vehicle data persistence  
34.8. Data collection and retention  
34.9. Storage diagnostics

### Chapter 35. Automotive Telemetry and Diagnostics
35.1. Car Telemetry architecture  
35.2. Telemetry data collection  
35.3. Vehicle metrics  
35.4. Performance metrics  
35.5. Diagnostic reporting  
35.6. Car Bugreport integration  
35.7. System logging  
35.8. Vehicle event logging  
35.9. Telemetry permissions and privacy  
35.10. Automotive diagnostics tools

## Part IX. Automotive Virtualization and Software-Defined Vehicle Architecture

### Chapter 36. Virtualized Android Automotive OS
36.1. Automotive virtualization architecture  
36.2. Hypervisor integration  
36.3. Virtualized AAOS guests  
36.4. VirtIO device interfaces  
36.5. Virtualized Vehicle HAL  
36.6. Virtualized audio  
36.7. Virtualized graphics  
36.8. Virtualized sensors  
36.9. Inter-VM communication  
36.10. Automotive virtualization security  
36.11. Cuttlefish automotive environments

### Chapter 37. AAOS Software-Defined Vehicle Architecture
37.1. Introduction to AAOS SDV  
37.2. SDV Core architecture  
37.3. SDV platform components  
37.4. Automotive service bundles  
37.5. Vehicle service lifecycle  
37.6. SDV middleware  
37.7. Vehicle service interface definition language (VSIDL)  
37.8. SOME/IP integration  
37.9. SDV Gateway  
37.10. SDV orchestration  
37.11. SDV service discovery  
37.12. SDV security architecture  
37.13. Integration between AAOS IVI and SDV

### Chapter 38. Automotive Display Safety
38.1. Display Safety architecture  
38.2. Safety-related display requirements  
38.3. DriverUI architecture  
38.4. Safety-critical display content  
38.5. High-availability rendering  
38.6. Safety monitoring  
38.7. Display failure detection  
38.8. Display recovery mechanisms  
38.9. Integration with instrument clusters  
38.10. Display Safety validation

### Chapter 39. Automotive Service Lifecycle and Software Updates
39.1. Automotive service lifecycle management  
39.2. Service bundle deployment  
39.3. Automotive update management  
39.4. Android OTA integration  
39.5. SDV update architecture  
39.6. Service versioning  
39.7. Service compatibility  
39.8. Update failure recovery  
39.9. Automotive software lifecycle testing

## Part X. AAOS Testing, Debugging, and Platform Validation

### Chapter 40. Automotive Testing Architecture
40.1. Automotive testing strategy  
40.2. Automotive CTS  
40.3. Automotive VTS  
40.4. Automotive Test Suite (ATS)  
40.5. CarService unit tests  
40.6. Car API tests  
40.7. Vehicle HAL tests  
40.8. Automotive integration tests  
40.9. Automotive UI tests  
40.10. Automotive hardware-in-the-loop testing  
40.11. Automotive compatibility requirements

### Chapter 41. AAOS Debugging and Diagnostic Tools
41.1. Automotive ADB debugging  
41.2. `dumpsys car_service`  
41.3. `cmd car_service`  
41.4. Vehicle property inspection  
41.5. VHAL event injection  
41.6. Power-state debugging  
41.7. Audio debugging  
41.8. Display debugging  
41.9. User management debugging  
41.10. Automotive log analysis  
41.11. Perfetto tracing  
41.12. Automotive bugreports  
41.13. Car Watchdog diagnostics

### Chapter 42. Automotive Platform Integration and Bring-Up
42.1. Automotive BSP integration  
42.2. AAOS product bring-up  
42.3. Automotive HAL integration  
42.4. Vehicle HAL bring-up  
42.5. Display and input bring-up  
42.6. Audio bring-up  
42.7. Automotive power integration  
42.8. Automotive multi-user configuration  
42.9. Automotive SELinux integration  
42.10. Automotive service validation  
42.11. CTS/VTS/ATS readiness  
42.12. Production integration checklist

## Part XI. Android 17 Release-Specific Analysis

### Chapter 43. Android 17 R1 Automotive Feature Inventory
43.1. Automotive framework changes  
43.2. CarService changes  
43.3. Car API changes  
43.4. Vehicle HAL changes  
43.5. Automotive audio changes  
43.6. Display and cockpit changes  
43.7. Automotive power management changes  
43.8. Automotive user management changes  
43.9. Automotive application changes  
43.10. Automotive security changes  
43.11. Automotive testing changes  
43.12. New, modified, and deprecated automotive features

### Chapter 44. Android 17 R2 Automotive Feature Inventory
44.1. R1-to-R2 automotive source-code differences  
44.2. Car framework changes  
44.3. CarService changes  
44.4. Vehicle HAL changes  
44.5. Automotive configuration changes  
44.6. Automotive application changes  
44.7. Automotive SDV changes  
44.8. Automotive compatibility changes  
44.9. Deprecated APIs and components  
44.10. Integration impact for OEM products

### Chapter 45. Android 17 Automotive Migration and Compatibility
45.1. Migration from previous AAOS releases  
45.2. Product configuration migration  
45.3. Automotive API compatibility  
45.4. Vehicle HAL compatibility  
45.5. SELinux policy migration  
45.6. Resource overlay compatibility  
45.7. Automotive service migration  
45.8. Automotive application migration  
45.9. Compatibility testing  
45.10. Integration risks and known limitations

## Appendices

- **Appendix A.** Automotive-specific AOSP repository inventory
- **Appendix B.** Complete Car API manager inventory
- **Appendix C.** Complete CarService implementation inventory
- **Appendix D.** Automotive HAL interface inventory
- **Appendix E.** Automotive system application inventory
- **Appendix F.** Automotive product configuration files
- **Appendix G.** Automotive framework and CarService overlay resources
- **Appendix H.** Automotive system properties
- **Appendix I.** Automotive permissions and SELinux domains
- **Appendix J.** Vehicle property reference
- **Appendix K.** Automotive debugging commands
- **Appendix L.** Android 17 R1/R2 source-code comparison
- **Appendix M.** Automotive test suites and test modules

## Primary source references

- [AOSP superproject](https://cs.android.com/android/platform/superproject/main)
- [Android Git repositories](https://android.googlesource.com/)
- [Car repository, Android 17 release branch](https://android.googlesource.com/platform/packages/services/Car/+/refs/heads/android17-release/)
- [Android Automotive documentation](https://source.android.com/docs/automotive)
- [AAOS SDV documentation](https://source.android.com/docs/automotive/sdv)
