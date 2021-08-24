/* 
 * Astro
 * 
 * @description Integration de mathématiques de base dans la comptabilité
 * 
 * @system Astro
 * @version 0.0.1
 * @requires system-runtime
 * 
 */

// uncomment this line if this system runs on node.js
// const runtime = require('system-runtime');

// uncomment this line to debug your system on node.js
// runtime.install('node_modules/system-runtime/extensions/mode-admin-server.json');

runtime.require('logger').level('debug');

/**
 * System Astro
 * @system
 */
runtime.system({
	"_id": "da724c86-3d2b-4b84-99f6-5e1ed86ccdde",
	"name": "Astro",
	"version": "0.0.1",
	"description": "Integration de mathématiques de base dans la comptabilité"
});


// Schemas, models and types creation


/**
 * Schema Book
 * @schema
 */
runtime.require('metamodel').schema({
	"_id": "graphdatabase",
	"_name": "Book",
	"_inherit": [
		"Nodes"
	],
	"title": "property",
	"author": "property"
});

/**
 * Model Book
 * @model
 */
runtime.require('metamodel').model({
	"_id": "graphdatabase",
	"_name": "Book",
	"_description": "",
	"title": {
		"description": "",
		"type": "string",
		"readOnly": false,
		"mandatory": false,
		"default": ""
	},
	"author": {
		"description": "",
		"type": "string",
		"readOnly": false,
		"mandatory": false,
		"default": ""
	}
});

/**
 * Type project
 * @type
 */
runtime.require('metamodel').type({
	"_id": "Graphdatabase",
	"name": "project",
	"description": "",
	"type": "object",
	"schema": {
		"property1": {
			"description": "",
			"type": "any",
			"mandatory": false,
			"default": ""
		},
		"property2": {
			"description": "",
			"type": "any",
			"mandatory": false,
			"default": ""
		}
	}
});

runtime.require('metamodel').create();


// Components creation


/**
 * Component GraphDatabase
 * @component
 */
new (runtime.require('Book'))({
	"_id": "GraphDatabase",
	"author": "",
	"title": ""
});


// Behaviors creation


// system behaviors

/**
 * @method start
 */


var param = {};

var table = dialog.findChild("tableWidget");
var buttonBox = dialog.findChild("buttonBox");
var statusLabel = dialog.findChild("statusLabel");

 buttonBox.accepted.connect(function() {dialog.close();});
    buttonBox.rejected.connect(function() {dialog.close();});

// Set columns
    table.setColumnCount(4);
    table.setHorizontalHeaderLabels(["A", "B", "C", "D"])
    table.setColumnWidth(1, 200);

    // Set rows
    table.setRowCount(5);

    // Set cell text
    table.item(1,0).text = "hello";

    // Set cell colors
    var item2 = table.item(1,1);
    item2.text = "colors";
    item2.background = "red";
    item2.foreground = "white";

    // Set cell checkable
    var item3 = table.item(1,2);
    item3.flags = 0x33; // See flags Qt::ItemFlags
    item3.text = "check-it";

// Start the system
runtime.system().start();
