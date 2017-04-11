
# Person
- Firstname <String>
- LastName <String>
- Email <String>
- EmailNotifications <Bool>
- Create()

# Broker
- Interactions List<Interaction>
- Tasks List<Task>
- Type <String>
- Create()
- Update()
- Delete()

# Alert
- DateDue <DateTime>
- Create()
- Update()
- Delete()

# Task
- Description <String>
- Created <DateTime>
- BrokerID <Broker>
- AlertID <Alert>
- StaffProfileID <StaffProfile>
- DateDue <DateTime>

# Interaction
- AlertID <Alert>
- Created <DateTime>
- Notes <String>
- CreatedBy <StaffProfile>
- BrokerID <Broker>
- Task <Task>
- Create()
- Update()
- Delete()

# StaffUser


# StaffProfile
- User <StaffUser>
- Role <String>
