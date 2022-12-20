
<img width="505" alt="Screenshot 2022-12-20 at 10 48 55 AM" src="https://user-images.githubusercontent.com/102694854/208732946-5bc5ee1e-a261-4434-847e-b518d2544655.png">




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