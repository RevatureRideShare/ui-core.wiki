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
* * email: string - contains the email address entered by the new user
* * firstName: string - contains the first name entered by the new user
* * lastName: string - contains the last name entered by the new user
* * phoneNumber: string - contains the phone number entered by the new user
* * role: Role - contains the role selected by the new user, rider or driver
* * allTrainingLocations: Observable<Array<TrainingLocation>> - contains all training locations
* * allHouseLocations: Observable<Array<HouseLocation>> - contains all house locations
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

## Services
### Login
* Methods:
* * login(email: string, password: string): Observable<any> - sends request to URL location and returns a user if found
### Registration
* Methods:
* * registerUser(user: User, password: string) : Observable<any> - sends request to URL location and returns a user if created
### All-Drivers
* Methods:
* * getAllDrivers() : Observable<any> - sends a request to the URL to retrieve a list of drivers
### All-Users
* Methods:
* * getAllUsers() : Observable<any> - sends a request to the URL to retrieve a list of non-admin users
* * updateUser(user: User) : Observable<any> - sends a request to the URL to update the user
### HousingLocation
* Methods:
* * getHousingLocations(): Observable<any> - sends a request to the URL to retrieve a list of HouseLocations
### TrainingLocation
* Methods:
* * getTrainingLocations(): Observable<any> - sends a request to the URL to retrieve a list of TrainingLocation
### Interceptor
* Methods:
* * intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> - intercepts an HttpRequest and inserts the JWT security token to the header of this request
## Pipes
### IsLocationPipe
* transform(values: HouseLocation[], locationName: string, pure: false): any - returns true if trainingLocation.trainingLocationName === locationName and filters HouseLocation based on it
## Actions
### LoginUserAction
* type: AllUsersActionTypes = ‘[LOGIN] Login User’
* payload: <email: string, password: string>
### LoginUserSuccessAction
* type: AllUsersActionTypes = ‘[LOGIN] Login User Success’
* payload: HttpResponse<any> (user: User in body, JWT: string in header)
### LoginUserFailAction
* type: AllUsersActionTypes = ‘[LOGIN] Login User Fail’
* payload: Error
### RegisterUserAction
* type: AllUsersActionTypes = ‘[REGISTER] Register User’
* payload: <user: User, password: string>
### RegisterUserSuccessAction
* type: AllUsersActionTypes = ‘[REGISTER] Register User Success’
* payload: HttpResponse<any> (user: User in body, JWT: string in header)
### RegisterUserFailAction
* type: AllUsersActionTypes = ‘[REGISTER] Register User Fail’
* payload: Error
### UpdateUserAction
* type: AllUsersActionTypes = ‘[UPDATE] Update User’
* payload: user: User
### UpdateUserSuccessAction
* type: AllUsersActionTypes = ‘[UPDATE] Update User Success’
* payload: user: User
### UpdateUserFailAction
* type: AllUsersActionTypes = ‘[UPDATE] Update User Fail’
* payload: Error
### LoadAllDriversAction
* type: AllUsersActionTypes = ‘[HOME] Load All Drivers’
### LoadAllDriversSuccessAction
* type: AllUsersActionTypes = ‘[HOME] Load All Drivers Success’
* payload: Array<User>
### LoadAllDriversFailAction
* type: AllUsersActionTypes = ‘[HOME] Load All Drivers Fail’
* payload: Error
### LoadAllUsersAction
* type: AllUsersActionTypes = ‘[ADMIN] Load All Users’
### LoadAllUsersSuccessAction
* type: AllUsersActionTypes = ‘[ADMIN] Load All Users Success’
* payload: Array<User>
### LoadAllUsersFailAction
* type: AllUsersActionTypes = ‘[ADMIN] Load All Fail’
* payload: Error
### LoadTrainingLocationsAction
* type: LoadTrainingLocationsActionTypes = ‘[TRAINING_LOCATION] Load Training Locations’
### LoadTrainingLocationsSuccessAction
* type: LoadTrainingLocationsActionTypes = ‘[TRAINING_LOCATION] Load Training Locations Success’
* payload: Array<TrainingLocation>
### LoadTrainingLocationsFailAction
* type: LoadTrainingLocationsActionTypes = ‘[TRAINING_LOCATION] Load Training Locations Fail’
* payload: Error
### LoadHousingLocationsAction
* type: LoadHousingLocationsActionTypes = ‘[HOUSING_LOCATION] Load Housing Locations’
### LoadHousingLocationsSuccessAction
* type: LoadHousingLocationsActionTypes = ‘[HOUSING_LOCATION] Load Housing Locations Success’
* payload: Array<HouseLocation>
### LoadHousingLocationsFailAction
* type: LoadHousingLocationsActionTypes = ‘[HOUSING_LOCATION] Load Housing Locations Fail’
* payload: Error
## Reducers
### AllUserReducer
* Handles all User-related actions:
* * LoadAllUsersAction
* * LoadAllUsersSuccessAction
* * LoadAllUsersFailAction
* * UpdateUserAction
* * UpdateUserSuccessAction
* * UpdateUserFailAction
* * LoadAllDriversAction
* * LoadAllDriversSuccessAction
* * LoadAllDriversFailAction
* * LoginUserAction
* * LoginUserSuccessAction
* * LoginUserFailAction
* * RegisterUserAction
* * RegisterUserSuccessAction
* * RegisterUserFailAction
### AllHousingReducer
* Handles all HouseLocation-related actions:
* * LoadHousingLocationsAction
* * LoadHousingLocationsSuccessAction
* * LoadHousingLocationsFailAction
### AllTrainingReducer
* Handles all TrainingLocation-related actions:
* * LoadTrainingLocationsAction
* * LoadTrainingLocationsSuccessAction
* * LoadTrainingLocationsFailAction
## Effects
### AllUserEffects
* loginUser$ - calls loginService.login and dispatches new LoginUserSuccessAction on a success and new LoginUserFailAction on a fail
* register$ - calls registerService.registerUser and dispatches new RegisterUserSuccessAction on a success and new RegisterUserFailAction on a fail
* getAllUsers$ - calls userService.getAllUsers and dispatches new LoadAllUsersSuccessAction on a success and LoadAllUsersFailAction on a fail
* getAllDrivers$ - calls driverService.getAllDrivers and dispatches new LoadAllDriversSuccessAction on a success and LoadAllDriversFailAction on a fail
* updateUser$ - calls userService.updateUser and dispatches new UpdateUserSuccessAction on a success and UpdateUserFailAction on a fail
### LocationEffects
* loadingTrainingLocation$ - calls trainingLocationService.getTrainingLocations and dispatches new LoadAllTrainingLocationsSuccessAction on a success and new LoadAllTrainingLocationsFailAction on a fail
* loadingHousingLocation$ - calls housingLocationService.getHousingLocations and dispatches new LoadAllHouseLocationsSuccessAction on a success and new LoadAllHouseLocationsFailAction on a fail
### RouteEffects
* redirectLoginHome$ - redirects user to /home component from Login component
* redirectRegisterHome$ - redirects user to /home component from Registration component

## JSON Server
### User Table
* Endpoint : /user
### HousingLocation Table
* Endpoint: /housing-location
### TrainingLocation Table
* Endpoint: /training-location


