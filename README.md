
Select Employee.empId, e.name, e.bonus
from employee e
left join Bonus b
   ON e.empId= b.empId
Where b.bonus < 1000
   OR b.bonus IS NULL;

Select name
from customer
where refree_id<> 2
 OR refree_id Is NULL;

Select class
From courses
Group By class
having count(student) >=5;

Select id, movie, description, rating
From Cinema
where id % 2 =1
  AND  description <> 'boring'
ORDER BY rating DESC;

select * from clients
where Year(enrollment_date) = 2025
order by enrollment_date desc;

Select session_type, count(*) As session_count
from sessions
Order by session_type;

Select c.first_name, c.last_name, p.program_name
from Clients c
Left JOIN programs p
   ON c.program_id = p.program_id;

select Progarm_id,
AVG(duration_minutes) AS avg_duration_minutes,
Count(*) AS Total_Number_of_Sessions,
from sessions s
JOIN clients c
ON s.programid= c.program_id
GROUP BY program_id
having count(*) > 50 ;

Select staff_id, Count(*) AS session_count
from sessions
where session_date>= DATEADD(Month, -12 getdate())
Group BY staff_id
HAVING count(*) >100;
