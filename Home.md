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

## Components
### Pages:
Login
* Redirects to:
* * Home Component
* * Registration Component
* Variables:
* * title: string - displays the title of the page
* * email: string - inputted email from user
* * password: string - inputted password from user
* * store: Store<IAppState> - contains the application state (injected via constructor)
* * router: Router - contains other routes in the application (injected via constructor)
* Path: “”
* Methods:
* * onRegister(): void - redirects to Registration Component
* * loginUser(): void - dispatches a new LoginUserAction

### Registration
* Redirects to:
* * Home Component
* * Login Component
* Variables:
* * user: User - contains user information for registration
* * password: string - contains password information for registration
* * loading$: Observable<boolean> - used to display a loading notification while request processes
* * error$ : Observable<Error> - used to display an error message if register() was not successful
* * allTrainingLocations: Observable<Array<TrainingLocation>> - contains all training locations
* * allHouseLocations: Observable<Array<HouseLocation>> - contains all house locations
* * filteredHouseLocations: Array<HouseLocation> - contains the filtered house locations
* * houseLocation: HouseLocation - house location information for registering user
* * trainingLocation: TrainingLocation - training location information for registering user
* * car: Car - car information for registering user
* * store: Store<IAppState> - contains the application state (injected via constructor)
* Path: “/registration”
* Methods:
* * ngOnInit() : void - sends request to backend to retrieve all locations
* * register() : void - dispatches a new RegisterUserAction

### Home
* Variables:
* * currUser: Observable<User> - contains the current user for the application
* * store: Store<IAppState> - contains the application state (injected via constructor)
* Path: “/home”
* Methods:
* * ngOnInit() : void - retrieves the current user

### Profile
* Variables:
* * loading$: Observable<boolean> - used to display a loading notification while request processes
* * error$ : Observable<Error> - used to display an error message if register() was not successful
* * user: User - user to make changes to
* * currentUser: Observable<User> - contains the current user for the application
* * active: boolean - current state of the checkbox
* Path: “/profile”
* Methods:
* * ngOnInit() - assigns the checkbox to true or false based on current user’s ride status
* * updateDriverStatus(user: User) : void - changes the activity of a driver to active or inactive

### **Individual:**
### Navbar
* Redirects to:
* * Home Component
* * Profile Component
* * Login Component (via Logout)
### Footer
* Displays company contact information
### Driver (Used to view all drivers)
* Variables:
* * allDrivers: Observable<Array<User>> - contains a list of all drivers
* * dataSource:  MatTableDataSource<User>() - contains the list of drivers in an NgMaterial DataSource to display in an NgMaterial table
* * displayedColumns: string[] - contains the fields to display in the NgMaterial table from allDrivers
* Methods:
* * ngOnInit() : void - load all drivers from backend and filter them for the template
### Admin (Used to view all users and remove any user)
* Variables:
* * allUsers: Observable<Array<User>> - contains a list of all non-admin users
* * displayedColumns: string[] - contains the fields to display in the NgMaterial table from allUsers
* Methods:
* * ngOnInit() : void - load all non-admin users from backend and display them
* * updateUser(user: User) : void - dispatches a new UpdateUserAction




