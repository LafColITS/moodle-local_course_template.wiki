## Example usage

The following example explains how to use this plugin to ensure that a set of newly-created courses have the same default content.

### Courses

For this example we assume that four courses will be created. These courses have the following values:

| fullname      | shortname     | idnumber |
| ------------- |-------------| -----|
| Sample Course 101-Fall 2017 | SC 101-Fall 2017 | 1000.201710 |
| Sample Course 204-Fall 2017 | SC 204-Fall 2017 | 2000.201710 |
| Sample Course 308-Fall 2017 | SC 308-Fall 2017 | 3000.201710 |
| Sample Course 102-Winter 2018 | SC 102-Winter 2018 | 1010.201720 |

These courses belong to two terms, Fall 2017 and Winter 2018. Fall 2017 is designated by the term code `201710`, while Winter 2018 is designated by the term code `201720`.

### Plugin configuration

We need to configure the plugin to recognize our term codes. This will be specific to your student information system and internal naming conventions. The plugin looks at the idnumbers of courses as they're created. Given the sample data above, the following [regular expression](https://www.digitalocean.com/community/tutorials/an-introduction-to-regular-expressions) describes the idnumber and returns the term code:

```
/[0-9]+\.([0-9]{6})/
```

For the three Fall 2017 courses that would return `201710`; for the Winter 2018 course it would return `201720`. The plugin's other setting, for template shortname, uses that value. The default setting is `Template-[TERMCODE]`. That means that when the plugin reads in the string `1000.201710` and returns the term code `201710`, it will look for a course with the shortname `Template-201710` to use as a template.

### Template course

The template course is just a course, albeit with a specially-named shortname as described above. You may add blocks and resources to this course. These blocks and resources will be copied into the new courses. For this example we create a new course with the following values:

| fullname      | shortname     | idnumber |
| ------------- |-------------| -----|
| Fall 2017 Template Course | Template-201710 | |

We add some blocks, plus a hidden URL resource that links out to our Moodle documentation for teachers.

### Creating courses

This plugin listens to the `\core\event\course_created` event and fires immediately on course creation. It will check each new course's idnumber. If it finds a matching template course, it will backup that course and restore it into the new course. If there's no matching template course found then it does nothing.

In our example, creating the four courses would lead to the three Fall 2017 courses receiving the specified blocks and the hidden URL resource, because of the existence of the template course. There's no template for Winter 2018, so it doesn't get them.

### Summary

1. Configure the plugin
2. Create one or more template courses
3. Upload/create your courses in the normal way