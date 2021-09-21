```js
{
 entities:{
  users: {
   1: {
      id: 1,
      username: 'Darrick',
      email: 'darrick@darrick.com',
      firstName: 'darrick',
      lastName: 'shin',
      zipcode: 12345,
      passwordDigest: '102931zoij0s9adj1k',
      sessionToken: '12930123jmasmdla',
      createdAt: 01/01/2000,
      updatedAt: 01/01/2000
   }
  },
  reviews: {
   1: {
      id: 1,
      rating: 5,
      comment: 'Yummy yummy in my tummy',
      userId: 1,
      businessId: 1,
      createdAt: 01/02/2000,
      updatedAt: 01/02/2000
   }
  },
  businesses: {
   1: {
      id: 1,
      title: 'TaterShop',
      phoneNum: '123-456-7890',
      timeOpen: '12:00 PM',
      timeClose: '12:00 AM',
      cost: '$',
      address: '12345 sampleaddress ave.',
      city: 'Los Angeles',
      state: 'California',
      zipcode: '90000',
      longitude: -180.0,
      latitude: -90.0,
      createdAt: 01/03/2000,
      updatedAt: 01/03/2000
   }
  },
  categories: {
   1: {
      id: 1,
      title: 'Taters',
      createdAt: 01/04/2000,
      updatedAt: 01/04/2000
   }
  }
 },
 sessions: {
  currentUserId: 1
 },
 errors: {
  login: ['Incorrect password or username'],
  reviewForm: ['Review cannot be blank']
 },
 ui: {
  loading: true/false
 }
}