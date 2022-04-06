Welcome to the scrap-monoi wiki!

`WITH actual_price AS
    (select
*
from (
SELECT
	"key",
	calendar_dt,
	"name",
	brand,
	origin,
	src,
	price as actual_price,
	ROW_NUMBER () OVER (
		PARTITION BY "key"
		ORDER BY
			calendar_dt 
		DESC
	)
FROM
	products
) a11
where a11.row_number = 1),
previous_price AS
    (select
*
from (
SELECT
	"key",
	calendar_dt,
	"name",
	brand,
	origin,
	src,
	price as previous_price ,
	ROW_NUMBER () OVER (
		PARTITION BY "key"
		ORDER BY
			calendar_dt 
		DESC
	)
FROM
	products
) a11
where a11.row_number = 2)
select
a11.calendar_dt,
a11."key",
a11.brand,
a11.origin,
a11.src,
a11.actual_price,
a12.previous_price,
TRUNC(((a11.actual_price - a12.previous_price)/a11.actual_price::NUMERIC)*100::numeric,1) as var
from
actual_price a11
inner join previous_price a12
on a11."key"  = a12."key"

`