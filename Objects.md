## Objects

Weird json like syntax. Commas between class members?
```
const restaurant = {
 name: 'ASB',
 guestCapacity: 75,
 guestCount: 0,
 checkAvailability: function (partySize) {
    let seatsLeft = this.guestCapacity - this.guestCount
    return partySize <= seatsLeft
 }
}
```
restaurant is a reference like in C# => same shallow/deep copy behavior (same for passing refs in functions)