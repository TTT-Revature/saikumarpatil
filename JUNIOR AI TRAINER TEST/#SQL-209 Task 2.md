## Question 1 
A normal unique constraint will not allow to book same seat twice. But after cancelling the ticket, the booking remains and it cannot be booked again. So, to solve this i have given seat_key so that even if ticket is cancelled it can be booked again.

create database airline_db;
use airline_db;

## Creating the table for flights
Create table flights(flight_id int primary key,
flight_no varchar(10), origin varchar(5), destination varchar(5), 
departure datetime, capacity int, base_fair not null );

## Creating the table for passengers
create table passengers( passenger_id int primary key, name varchar(30), email(50));

## inserting the data for flights
insert into flights(flight_id, flight_no, origin , destination, departure, capacity, base_fare)
values
(1, 'RA101', 'maa', 'blr', '2026-12-20 06:00', 6, 3200),
(2, 'RA102', 'blr', 'maa', '2026-12-20 19:00', 6, 3400),
(3, 'RA205', 'maa', 'maa', '2026-12-21 09:30', 4, 4100);

## inserting the data for passengers
insert into passengers(passenger_id, name, email)
values
(1, 'arun',   'arun@mail.com'),
(2, 'bindu',  'bindu@mail.com'),
(3, 'chetan', 'chetan@mail.com'),
(4, 'dhivya', 'dhivya@mail.com'),
(5, 'ezhil',  'ezhil@mail.com');


## Question 2
Select f.flight_id, f.flight.no, flight.capacity, 
sum(b.status='confirmed') as confirmed_seats, 
round (sum(b.status='confirmed')*100/f.capacity, 2) as load_factor_percentage,
sum(if(b.status='confirmed', b.fare_paid, 0)) as revenue from flights f
left join bookings b on b.flight_id = f.flight_id
Group by f.flights_id, f.flight_no, f.capacity
order by f.flight_id; 

## Question 3
Select p.name, count(*) as confirmed bookings, group_concat(concat_ws(f.origin, f.destination))as route_flown from passengers p
join bookings b on b.passenger_id = p.passenger_id
join flights f on f.flight_id = b.flight_id
where b.status = 'confirmed'
group by p.name
having count(*)>1;

