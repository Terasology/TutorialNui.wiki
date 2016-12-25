###Box
	{
	  "type": "WikiScreen",
	  "contents": {
		"type": "relativeLayout",
		"contents": [
		  {
			"type": "UIBox",
			"layoutInfo": {
			  "width": 300,
			  "height": 300,
			  "position-horizontal-center": {},
			  "position-vertical-center": {}
			},
			"content": {
			  "type": "relativeLayout",
			  "contents": [
				{
				  "type": "UILabel",
				  "text": "UILabel inside a UIBox"
				  "layoutInfo": {
					"position-horizontal-center": {},
					"position-vertical-center": {}
				  }
				}
			  ]
			}
		  }
		]
	  }
	}

###Button
	{
	  "type": "WikiScreen",
	  "contents": {
		"type": "relativeLayout",
		"contents": [
		  {
			"type": "UIButton",
			"layoutInfo": {
			  "width": 300,
			  "height": 300,
			  "position-horizontal-center": {},
			  "position-vertical-center": {}
			},
			"image":"engine:flag_en",
			"text":"UIButton",
			"clickSound":"engine:FootGrass1",
			"clickVolume": 2
		  }
		]
	  }
	}