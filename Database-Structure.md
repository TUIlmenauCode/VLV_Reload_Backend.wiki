In this page, we discuss the structure of the database: 

![Schema](https://raw.githubusercontent.com/TUIlmenauCode/VLV_Reload_Backend/master/Images/dbDesigner.png)


### SQL : 


```SQL

CREATE TABLE `Student` (
	`studentID` int(11) NOT NULL AUTO_INCREMENT,
	`name` varchar(128) NOT NULL,
	`email` varchar(128) NOT NULL,
	`password` varchar(128) NOT NULL,
	`avatar` varchar(128) NOT NULL,
	`group` int NOT NULL,
	PRIMARY KEY (`studentID`)
);

CREATE TABLE `Event` (
	`eventID` int(11) NOT NULL AUTO_INCREMENT,
	`title` varchar(256) NOT NULL,
	`description` varchar(2048) NOT NULL,
	`eventtyp` int(2048) NOT NULL,
	`prof` int(11) NOT NULL,
	`orginID` varchar(64) NOT NULL,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`eventID`)
);

CREATE TABLE `EventType` (
	`eventtypID` int(11) NOT NULL AUTO_INCREMENT,
	`name` varchar(11) NOT NULL,
	`created` TIMESTAMP(11) NOT NULL,
	`updated` TIMESTAMP(11) NOT NULL,
	PRIMARY KEY (`eventtypID`)
);

CREATE TABLE `Termin` (
	`dateID` int NOT NULL AUTO_INCREMENT,
	`event` int NOT NULL,
	`start` DATETIME NOT NULL,
	`end` DATETIME NOT NULL,
	`room` DATETIME NOT NULL,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`dateID`)
);

CREATE TABLE `Room` (
	`roomID` int(11) NOT NULL AUTO_INCREMENT,
	`name` varchar(11) NOT NULL,
	`created` TIMESTAMP(11) NOT NULL,
	`update` TIMESTAMP(11) NOT NULL,
	PRIMARY KEY (`roomID`)
);

CREATE TABLE `TimeTable` (
	`timeTableID` int NOT NULL AUTO_INCREMENT,
	`termin` int NOT NULL,
	`owner` int NOT NULL,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`timeTableID`)
);

CREATE TABLE `prof` (
	`profID` int(11) NOT NULL AUTO_INCREMENT,
	`name` int(11) NOT NULL AUTO_INCREMENT,
	`created` DATETIME(11) NOT NULL,
	`updated` DATETIME(11) NOT NULL,
	PRIMARY KEY (`profID`)
);

CREATE TABLE `Course` (
	`courseID` int(11) NOT NULL AUTO_INCREMENT,
	`name` varchar(128) NOT NULL AUTO_INCREMENT,
	`degree` int(11) NOT NULL,
	`created` TIMESTAMP(11) NOT NULL,
	PRIMARY KEY (`courseID`)
);

CREATE TABLE `SeminarGroup` (
	`groupID` bigint NOT NULL AUTO_INCREMENT,
	`name` varchar(128) NOT NULL,
	`course` bigint(128) NOT NULL,
	`semester` int NOT NULL,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`groupID`)
);

CREATE TABLE `AcademicDegree` (
	`degreeID` int NOT NULL AUTO_INCREMENT,
	`name` varchar(32) NOT NULL AUTO_INCREMENT,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`degreeID`)
);

CREATE TABLE `GroupsTermins` (
	`relGroupTerminID` int(11) NOT NULL AUTO_INCREMENT,
	`termin` int(11) NOT NULL,
	`group` int(11) NOT NULL,
	`created` TIMESTAMP NOT NULL,
	`updated` TIMESTAMP NOT NULL,
	PRIMARY KEY (`relGroupTerminID`)
);

CREATE TABLE `Semester` (
	`semesterID` int(11) NOT NULL AUTO_INCREMENT,
	`name` int(11) NOT NULL AUTO_INCREMENT,
	`created` TIMESTAMP(11) NOT NULL AUTO_INCREMENT,
	`updated` TIMESTAMP(11) NOT NULL AUTO_INCREMENT,
	PRIMARY KEY (`semesterID`)
);

ALTER TABLE `Student` ADD CONSTRAINT `Student_fk0` FOREIGN KEY (`group`) REFERENCES `SeminarGroup`(`groupID`);

ALTER TABLE `Event` ADD CONSTRAINT `Event_fk0` FOREIGN KEY (`eventtyp`) REFERENCES `EventType`(`eventtypID`);

ALTER TABLE `Event` ADD CONSTRAINT `Event_fk1` FOREIGN KEY (`prof`) REFERENCES `prof`(`profID`);

ALTER TABLE `Termin` ADD CONSTRAINT `Termin_fk0` FOREIGN KEY (`event`) REFERENCES `Event`(`eventID`);

ALTER TABLE `Termin` ADD CONSTRAINT `Termin_fk1` FOREIGN KEY (`room`) REFERENCES `Room`(`roomID`);

ALTER TABLE `TimeTable` ADD CONSTRAINT `TimeTable_fk0` FOREIGN KEY (`termin`) REFERENCES `Termin`(`dateID`);

ALTER TABLE `TimeTable` ADD CONSTRAINT `TimeTable_fk1` FOREIGN KEY (`owner`) REFERENCES `Student`(`studentID`);

ALTER TABLE `Course` ADD CONSTRAINT `Course_fk0` FOREIGN KEY (`degree`) REFERENCES `AcademicDegree`(`degreeID`);

ALTER TABLE `SeminarGroup` ADD CONSTRAINT `SeminarGroup_fk0` FOREIGN KEY (`course`) REFERENCES `Course`(`courseID`);

ALTER TABLE `SeminarGroup` ADD CONSTRAINT `SeminarGroup_fk1` FOREIGN KEY (`semester`) REFERENCES `Semester`(`semesterID`);

ALTER TABLE `GroupsTermins` ADD CONSTRAINT `GroupsTermins_fk0` FOREIGN KEY (`termin`) REFERENCES `Termin`(`dateID`);

ALTER TABLE `GroupsTermins` ADD CONSTRAINT `GroupsTermins_fk1` FOREIGN KEY (`group`) REFERENCES `SeminarGroup`(`groupID`);
```


