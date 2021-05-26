> > > {
> > >     entities: {
> > >         users: {
> > >             1: {
> > >                 id: 1,
> > >                 firstname: "Jim",
> > >                 lastname: "Halpert",
> > >                 reviews: [11, 21]
> > >             }
> > >             2: {
> > >                 id: 1,
> > >                 firstname: "Pam",
> > >                 lastname: "Beesly",
> > >                 reviews: [12, 22]
> > >             }
> > >         }
> > >         businesses: {
> > >             31: {
> > >                 id: 31,
> > >                 name: "Benihana",
> > >                 address: "16226 Ventura Blvd",
> > >                 city: "Encino",
> > >                 state: "CA",
> > >                 phoneNumber: "9871234567",
> > >                 hours: "10am to 9pm",
> > >                 reviews: [11, 21]
> > >             }
> > >             32: {
> > >                 id: 32,
> > >                 name: "Taco de Mexico",
> > >                 address: "14555 Beverly Blvd",
> > >                 city: "Santa Monica",
> > >                 state: "CA",
> > >                 phoneNumber: "5686783456",
> > >                 hours: "10am to 9pm",
> > >                 reviews: [12, 22],
> > >             }
> > >         }
> > >         reviews: {
> > >             11: {
> > >                 id: 11,
> > >                 rating: 3,
> > >                 title: "Place was just okay",
> > >                 body: "Not that bad, but not that good either",
> > >                 user_id: 1,
> > >                 business_id: 31
> > >             }
> > >             12: {
> > >                 id: 12,
> > >                 rating: 5,
> > >                 title: "Awesome business!!",
> > >                 body: "Love this place, would definitely recommend",
> > >                 user_id: 2,
> > >                 business_id: 32
> > >             }
> > >         }
> > >     }
> > >     ui: {
> > >         loading: true/false
> > >       },
> > >       errors: {
> > >         login: ["Incorrect username/password"],
> > >         review: ["Review body cannot be blank", "Rating cannot be blank"],
> > >       },
> > >       session: { currentUser: 10 }
> > >     }
> > > }
> > > ***
