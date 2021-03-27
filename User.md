`UserDTO` has everything from `User` entity except `password`. `UserRestrictedDTO` only has `id`, `cid`, `nick`, `firstName`, `lastName` and `acceptanceYear`. This is the representation that's viewed **at most** for non-admin signed in users. 

MembershipDTO
MembershipRestrictedDTO

* UserDetailsDTO