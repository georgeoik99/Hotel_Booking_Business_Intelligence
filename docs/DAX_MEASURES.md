# DAX Measures

All measures are implemented in the semantic model (`hotel_bookings.tmdl`).

## Total Bookings
```DAX
Total Bookings = COUNTROWS(hotel_bookings)
```
Format: `#,0`

## Cancellations
```DAX
Cancellations = SUM(hotel_bookings[is_canceled])
```
Format: `#,0`

## Cancellation Rate
```DAX
Cancellation Rate = DIVIDE([Cancellations], [Total Bookings])
```
Format: `0.0%`

## Avg ADR
```DAX
Avg ADR = AVERAGE(hotel_bookings[adr])
```
Format: `#,0.00`

## Median ADR
```DAX
Median ADR = MEDIAN(hotel_bookings[adr])
```
Format: `#,0.00`

## Avg Lead Time
```DAX
Avg Lead Time = AVERAGE(hotel_bookings[lead_time])
```
Format: `0.0`

## Avg Stay
```DAX
Avg Stay = AVERAGE(hotel_bookings[total_stay_nights])
```
Format: `0.00`

## Total Guests
```DAX
Total Guests = SUMX(hotel_bookings, hotel_bookings[adults] + COALESCE(hotel_bookings[children], 0) + hotel_bookings[babies])
```
Format: `#,0`

## Avg Party Size
```DAX
Avg Party Size = AVERAGEX(hotel_bookings, hotel_bookings[adults] + COALESCE(hotel_bookings[children], 0) + hotel_bookings[babies])
```
Format: `0.00`

## Repeat Guests
```DAX
Repeat Guests = SUM(hotel_bookings[is_repeated_guest])
```
Format: `#,0`

## Repeat Guest Rate
```DAX
Repeat Guest Rate = DIVIDE([Repeat Guests], [Total Bookings])
```
Format: `0.0%`

## Special Request Bookings
```DAX
Special Request Bookings = SUM(hotel_bookings[has_special_request])
```
Format: `#,0`

## Special Request Rate
```DAX
Special Request Rate = DIVIDE([Special Request Bookings], [Total Bookings])
```
Format: `0.0%`

## Avg Special Requests
```DAX
Avg Special Requests = AVERAGE(hotel_bookings[total_of_special_requests])
```
Format: `0.00`

## Room Reassignments
```DAX
Room Reassignments = SUM(hotel_bookings[room_reassigned])
```
Format: `#,0`

## Room Reassignment Rate
```DAX
Room Reassignment Rate = DIVIDE([Room Reassignments], [Total Bookings])
```
Format: `0.0%`

## No Shows
```DAX
No Shows = CALCULATE([Total Bookings], hotel_bookings[reservation_status] = "No-Show")
```
Format: `#,0`

## No-Show Rate
```DAX
No-Show Rate = DIVIDE([No Shows], [Total Bookings])
```
Format: `0.0%`

## Booking Change Rate
```DAX
Booking Change Rate = DIVIDE(CALCULATE([Total Bookings], hotel_bookings[booking_changes] > 0), [Total Bookings])
```
Format: `0.0%`

## Parking Request Rate
```DAX
Parking Request Rate = DIVIDE(CALCULATE([Total Bookings], hotel_bookings[required_car_parking_spaces] > 0), [Total Bookings])
```
Format: `0.0%`

## Avg Booking Changes
```DAX
Avg Booking Changes = AVERAGE(hotel_bookings[booking_changes])
```
Format: `0.00`
