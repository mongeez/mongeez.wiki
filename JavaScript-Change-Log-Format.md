### Why use the JavaScript format? ###
The JavaScript change log format allows using Mongeez with migrations that would be runnable directly by MongoDB.  This makes it easier to get started with Mongeez, by decreasing the amount of new syntax to learn.  It also decreases product tie-in; you can easily import manual migrations into the Mongeez format by adding some comments, and still be able to use the same scripts outside of Mongeez if needed.

### Example ###
Here's an example of the JavaScript change log format.

```javascript
// mongeez formatted javascript

// changeset mlysaght:ChangeSet-1
db.organization.insert({
    "Name" : "10Gen", "Location" : "NYC", DateFounded : {"Year" : 2008, "Month" : 01, "day" :01}
});
db.organization.insert({
    "Name" : "SecondMarket", "Location" : "NYC", DateFounded : {"Year" : 2004, "Month" : 05, "day" :04}
});

// changeset mlysaght:ChangeSet-2
db.user.insert({ "Name" : "Michael Lysaght"});
db.user.insert({ "Name" : "Oleksii Iepishkin"});

// changeset someuser:cs3 runAlways:true
db.organization.update({Location : "NYC"}, {$set : {Location : "NY"}}, false, true);

// changeset someotheruser:cs4 runAlways:false
db.organization.find().forEach(function(org) {
    var year = org.DateFounded.Year;
    var month = org.DateFounded.Month;
    var day = org.DateFounded.day;
    //Year is minimum required information
    if (year != null) {
        var date = new Date();
        if (month != null) {
            if (day != null) {
                date.setUTCDate(day);
            }
            date.setMonth(month - 1);
        }
        date.setFullYear(year);
    }
    if (date != null) {
        db.organization.update({Organization : org.Organization}, {$set : {DateFounded : date}});
    } else {
        db.organization.update({Organization : org.Organization}, {$unset : {DateFounded : 1 }});
    }
});
```

### Syntax Details ###
JavaScript change log files must have a ".js" file name extension to be properly recognized.  Additionally, they must start with a comment line "// mongeez formatted javascript".

Each change set must start with a specially formatted comment.  This comment is of the form "// changeset AUTHOR:CHANGEID [OPTIONS]".  AUTHOR is the author of the changeset.  CHANGEID is an identifier for the changeset.  Both of these allow the letter A-Z, digits, underscores, and hyphens.  Currently, there is only one option supported, "runAlways".  It defaults to false.  If set to true, that changeset will be executed every time Mongeez runs, as opposed to only if the changeset hasn't already been executed.

Within a change set, you can include any JavaScript statements that are relevant to the migration.  This includes standard MongoDB insert/update/save/remove statements, but can also include complex logic such as looping and conditionals.  Whitespace and JavaScript comments can be used freely both between and within change sets.