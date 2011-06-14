### Create Changelogs in the following format

    <mongoChangeLog>
        <changeSet changeId="ChangeSet-1" author="mlysaght">
            <script>
                db.organization.insert({
                  "Name" : "10Gen”, "Location" : "NYC”, DateFounded : {"Year":2008, "Month":01, "day":01}});
                db.organization.insert({
                  "Name" : "SecondMarket”, "Location" : "NYC”, DateFounded : {"Year":2004, "Month":5, "day":4}});
            </script>
        </changeSet>
        <changeSet changeId="ChangeSet-2" author="mlysaght">
            <script>
                db.user.insert({ "Name" : "Michael Lysaght"});
            </script>
            <script>
                db.user.insert({ "Name" : "Oleksii Iepishkin"});
            </script>
        </changeSet>
    </mongoChangeLog>

### create a mongeez.xml file that include all changelogs
    <changeFiles>
        <file path="changeset1.xml"/>
        <file path="changeset2.xml"/>
    </changeFiles>

### Executing the code directly
    Mongeez mongeez = new Mongeez();
    mongeez.setFile(new ClassPathResource(”/path_to/mongeez.xml"));
    mongeez.setMongo(new Mongo(host, port));
    mongeez.setDbName(”yourDbName");
    mongeez.process();

### Executing the code using Spring integration
    <mongoChangeLog>
    <changeSet changeId="ChangeSet-1" author="mlysaght">
        <script>
            db.organization.insert({
               "Organization" : "10Gen”, "Location" : "NYC”, DateFounded : {"Year" : 2008, "Month" : 01, "day" :01}});
            db.organization.insert({
     "Organization" : "SecondMarket”, "Location" : "NYC”, DateFounded : {"Year" : 2004, "Month" : 5, "day" :4}});
        </script>
    </changeSet>
    <changeSet changeId="ChangeSet-2" author="mlysaght">
        <script>
            db.user.insert({ "Name" : "Michael Lysaght"});
        </script>
        <script>
            db.user.insert({ "Name" : "Oleksii Iepishkin"});
        </script>
    </changeSet>
    </mongoChangeLog>
