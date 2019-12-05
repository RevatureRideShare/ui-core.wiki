# What Does This UI Consist Of?

## Models (POJOs)
### **Enums:**

### RideStatus
* Inactive = “INACTIVE”
* Active = “ACTIVE”
### Role
* Admin = “ADMIN”
* Rider = “RIDER”
* Driver = “DRIVER”
### **Classes:**
### User
* email: string
* firstName: string
* lastName: string
* phoneNumber: string
* rideStatus: RideStatus
* role: Role
* accountStatus: boolean
* houseLocation: HouseLocation
* carDto: Car
### Car
* seatNumber: number
### TrainingLocation
* trainingLocationID: number
* trainingLocationName: string
### HouseLocation
* locationID: number
* address1: string
* address2: string
* city: string
* state: string
* zipCode: string
* housingLocationName: string
* trainingLocation: TrainingLocation
### **States:**
### IAppState
* userState: IUserState
* locationState: ILocationState
### IUserState
* authorization: string
* currentUser: User
* allUsers: Array<User>
* loading: boolean
* error: Error
### ILocationState
* allTrainingLocations: Array<TrainingLocation>
* allHousingLocations: Array<HouseLocation>
* loading: boolean
* error: Error


