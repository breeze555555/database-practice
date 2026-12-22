# database-practice
电影(movie_ID,title,type,runtime,release_date,director,starring),主码:(movie_ID)
顾客(c_ID,name,phone),主码:(c_ID)
放映厅(hall_ID,mode,capacity,location),主码:(hall_ID)
排场(schedule_ID,date,time,price,number,movie_ID,hall_ID),主码:(schedule_ID);
外码:(movie_ID),(hall_ID)
电影票(ticket_ID,seat_num,c_ID,schedule_ID),主码:(ticket_ID);外码:(c_ID),(schedule_ID)
