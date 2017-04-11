# Staff
- Password
- Create()
- Update()
- Delete()

# Person
- Firstname <String>
- LastName <String>
- Email <String>
- Notifications <Bool>
- Create()

# Broker
- Interactions List<Interaction>
- ActionItems List<ActionItem>
- Type <String>
- Create()
- Update()
- Delete()

# Alert
- DateDue <DateTime>
- Create()
- Update()
- Delete()

# ActionItem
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
- ActionItem <ActionItem>
- Create()
- Update()
- Delete()

# StaffUser


# StaffProfile
- User <StaffUser>
