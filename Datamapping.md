Once you have set up a table you need to set up the datamapping. It is crutial for you to know one important difference: the table with the imported data is not the target-table of the final data. For example you upload a csv-file in a table named `fleximport_users`, but your data will finally fill the table `auth_user_md5`, where the real users of Stud.IP are stored. The first table `fleximport_users` hat no other purpose as to temporarily store data of your csv-file.

Now you need to tell Fleximport how data from your data-table is going to be mapped to the final Stud.IP-table.

## The simple-mapping window

Click on the matching-icon on top of the table. A new window appears in which you can manage the mappings of the table-fields. On the left side is the field of the target table. And on the right side you see a select-box, where you can select a field from the data-table. So you can define that the column `Nutzername` from your uploaded data-table will match to `username` from the `auth_user_md5`-table in Stud.IP. In fact it doesn't matter if you even misspelled `Nutzername` as long as you select the correct matching.

### Fixed values matching

You can also select a *fixed value* to match to a table-field. For example in the courseimport in the table `seminare` you can set the field `duration_time` to a fixed value `-1` to define that all imported courses shall be non-ending courses.

### Special matchings

In a few tables and a few fields you have the ability to set a special matching to get a very special import-result. For example in the courseimport you can try to match the primary key `seminar_id` to the course-number of the imported table. This means that Fleximport searches the courses in Stud.IP for the coursenumber. And when it finds one it matches its `seminar_id` to the `seminar_id` to the imported course. And yes that means that the imported data will not create a new course but rather update the existing course that was identified by the course-number.

### Dynamic fields

Okay, that was really a special matching. Another special matching is the custom field `fleximport_dozenten` in the courseimport that appears at the end of the field-list. This *field* is not a real field in the database but a dynamic field. You can set user_ids or usernames or emails of teachers here to define whose course this is. You can define which data-table field is responsible and which format will be expected for the values of this field.

### Plugin matchings

At some fields it says "already matched by a plugin". This means there is a plugin in the plugins-folder that is responsible for the matching of the field. This might be needed for any kind of calculation. For example you can create the course-description with a template or you can calculate the username from the given email-adress. Such calculations can be done with those plugins. See next chapter.

