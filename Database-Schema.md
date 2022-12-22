
<img width="486" alt="Screenshot 2022-12-21 at 8 03 12 PM" src="https://user-images.githubusercontent.com/102694854/209046747-aa3030c2-bbbc-45bf-8424-3328bc5d1bbf.png">




Table users {
  id integer
  email text
  password text
  username text
  first_name text
  last_name text
  created_at datetime
  updated_at datetime
}

Table notes {
  id integer
  user_id integer
  title text
  body text
  created_at datetime
  updated_at datetime
}

Table notebooks {
  id integer
  user_id integer
  note_id integer
  title text
}

Table tags {
  id integer
  name text
  note_id integer
}





Ref: "notes"."id" < "tags"."note_id"

Ref: "users"."id" < "notes"."user_id"

Ref: "users"."id" < "notebooks"."user_id"

Ref: "notes"."id" < "notebooks"."note_id"