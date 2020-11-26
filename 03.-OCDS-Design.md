### Categorization

The Project is focused on dealing with a number of different categories of energy efficiency goods. In order to cover all of those categories and build software in a way that will allow sort of prescription for execution by json-scenarios, the following approach is designed:

**Category of efficient goods**

Each category of energy efficiency goods - is a separate entity - record where all the information related to this specific category is contained. `category` object contains a general information and description:

```
{
  "category": {
    "id": "",
    "title": "Directional Lighting",
    "description": "Includes directional lamps, light emitting diode (LED) lamps and control gear. The regulation covers minimum energy performance requirements for mains voltage filament lamps (GLS and mains voltage halogens), other filament lamps (low voltage halogens), high intensity discharge lamps and other lamps (primarily LEDs).",
    "classification": {
      "id":"31500000-1",
      "schema":"CPV",
      "description":"Lighting equipment and electric lamps"
    }
  }
}
```

**Category items**

To specify a list of the types of goods available under this category items array is included inside category. Each item element together with a general information contains also a link to the eGP eCatalogue system described as an additionalClassification  

```
{
  "category": {
    "items": [
      {
        "id": "1",
        "description": "Incandescent",
        "classification": {
          "scheme": "CPV",
          "id": "31511000-1"
        },
        "additionalClassifications": [
          {
            "scheme": "ProzorroMarketProfile",
            "id": "799120-0001"
          }
        ]
      },
      {
        "id": "2",
        "description": "Halogen",
        "classification": {
          "scheme": "CPV",
          "id": "31512000-8"
        },
        "additionalClassifications": [
          {
            "scheme": "ProzorroMarketProfile",
            "id": "799120-0001"
          }
        ]
      },
      {
        "id": "3",
        "description": "Fluorescent",
        "classification": {
          "scheme": "CPV",
          "id": "31514000-2"
        },
        "additionalClassifications": [
          {
            "scheme": "ProzorroMarketProfile",
            "id": "799120-0001"
          }
        ]
      },
      {
        "id": "4",
        "description": "LED",
        "classification": {
          "scheme": "CPV",
          "id": "31512341-2"
        },
        "additionalClassifications": [
          {
            "scheme": "ProzorroMarketProfile",
            "id": "799120-0001"
          }
        ]
      }
    ]
  }
}
```

**Category criteria**

In order to reflect a decision making tree, a `criteria` array is included into the category according to [ocds_requirements_extension](https://github.com/open-contracting-extensions/ocds_requirements_extension). These `criteria` describe the sequence of related questions, where answers are needed to reflect the specific needs that the Procuring Entity intends to purchase.

```
{
  "category": {
    "criteria": [
      {
        "id":"1",
        "title":"What do you need",
        "requirementGroups": [
          {
            "id": "1-1",
            "description":"Purchase of specific unit",
            "requirements": [
              {
                "id": "1-1-a",
                "title": "Exact lamp",
                "dataType": "boolean",
                "expectedValue": true
              },
              {
                "id":"1-1-a",
                "title": "Electric power, watts (Wt)",
                "dataType": "number"
              },
              {
                "id":"1-1-b",
                "title": "Number of units",
                "dataType": "integer",
                "minValue": 1
              }
            ]
          },
          {
            "id": "1-2",
            "description":"Purchase of lighting project",
            "requirements": [
              {
                "id": "1-2-a",
                "title": "Lighting Project",
                "dataType": "boolean",
                "expectedValue": true
              },
              {
                "id":"1-2-b",
                "title":"Please specify",
                "dataType":"string",
                "optionsGroup": {
                  "description": "Typical lighting projects",
                  "options": [
                    {
                      "id": "1-2-b-1",
                      "value":"1-2-b-1",
                      "description": "Kitchen"
                    },
                    {
                      "id": "1-2-b-2",
                      "value":"1-2-b-2",
                      "description": "Dining"
                    },
                    {
                      "id": "1-2-b-3",
                      "value":"1-2-b-3",
                      "description": "Living space"
                    },
                    {
                      "id": "1-2-b-4",
                      "value":"1-2-b-4",
                      "description": "Desk lighting"
                    },
                    {
                      "id": "1-2-b-5",
                      "value":"1-2-b-5",
                      "description": "Laundry"
                    }
                  ]
                }
              }
            ]
          }
        ]
      },
      {
        "id": "",
        "title": "Lamp fitting and type",
        "requirementGroups": [
          {
            "id": "",
            "requirements": [
              {
                "id": "E14",
                "title": "E14",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "integer",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"1",
                      "description": "Incandescent"
                    },
                    {
                      "id": "",
                      "value":"2",
                      "description": "Halogen"
                    },
                    {
                      "id": "",
                      "value":"3",
                      "description": "Fluorescent"
                    },
                    {
                      "id": "",
                      "value":"4",
                      "description": "LED"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "E27",
                "title": "E27",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "integer",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"1",
                      "description": "Incandescent"
                    },
                    {
                      "id": "",
                      "value":"2",
                      "description": "Halogen"
                    },
                    {
                      "id": "",
                      "value":"3",
                      "description": "Fluorescent"
                    },
                    {
                      "id": "",
                      "value":"4",
                      "description": "LED"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "E40",
                "title": "E40",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"1",
                      "description": "Incandescent"
                    },
                    {
                      "id": "",
                      "value":"2",
                      "description": "Halogen"
                    },
                    {
                      "id": "",
                      "value":"4",
                      "description": "LED"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "G6.35",
                "title": "G6.35",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"2",
                      "description": "Halogen"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "G23",
                "title": "G23",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"3",
                      "description": "Fluorescent"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "2G11",
                "title": "2G11",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"2",
                      "description": "Halogen"
                    }
                  ]
                }
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id": "G5",
                "title": "G5",
                "dataType": "boolean",
                "illustration": "",
                "exectedValue": true
              },
              {
                "id": "",
                "title": "Type of lamp",
                "dataType": "",
                "optionsGroup": {
                  "description": "Please select a lamp type you need from the list of  compatible ones",
                  "options": [
                    {
                      "id": "",
                      "value":"3",
                      "description": "Fluorescent"
                    }
                  ]
                }
              }
            ]
          }
        ]
      },
      {
        "id": "",
        "title": "Mode of use",
        "description":"Please provide information about timeframe",
        "requirementGroups": [
          {
            "id":"",
            "requirements":[
              {
                "id":"",
                "title":"Information is not available",
                "dataType":"boolean",
                "exectedValue":true
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id":"",
                "title":"Information is available",
                "dataType":"boolean",
                "exectedValue":true
              },
              {
                "id": "",
                "title": "Working hours per day",
                "dataType": "integer"
              },
              {
                "id": "",
                "title": "Working days per week",
                "dataType": "integer"
              }
            ]
          }
        ]
      },
      {
        "id": "",
        "title": "Tarrifs",
        "description":"Do you know a current electricity tarrif?",
        "requirementGroups": [
          {
            "id":"",
            "requirements":[
              {
                "id":"",
                "title":"Information is not available",
                "dataType":"boolean",
                "exectedValue":true
              }
            ]
          },
          {
            "id": "",
            "requirements": [
              {
                "id":"",
                "title":"Information is available",
                "dataType":"boolean",
                "exectedValue":true
              },
              {
                "id": "",
                "title": "Price of electricity (UAH / kWh)",
                "dataType": "number"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

**Category conversions**

In order to allow calculation of available valiants once Procuring Entities' need is captured, `conversions` block is also included into `category` according to [eOCDS-conversions](https://github.com/eOCDS-Extensions/eOCDS-conversions) 

```
{
  "category": {
    "conversions":[
      {
        "id":"",
        "relatesTo":"requirement",
        "relatedItem":"1-2-b",
        "description":"Required illumination min, lux (lx)",
        "coefficients":[
          {
            "id":"",
            "value":"1-2-b-1",
            "coefficient":108
          },
          {
            "id":"",
            "value":"1-2-b-2",
            "coefficient":54
          },
          {
            "id":"",
            "value":"1-2-b-3",
            "coefficient":54
          },
          {
            "id":"",
            "value":"1-2-b-4",
            "coefficient":431
          },
          {
            "id":"",
            "value":"1-2-b-5",
            "coefficient":323
          }
        ]
      }  
    ]
  }
}
```

### ****Requisition****

Having all the options available under this category and described with a criteria, by providing its answers Procuring Entity identifies a specific need. 

**Requested Need**

In order to reflect values and features selected by Procuring Entity while identifying its need, one more high-level object - `requestedNeed` is used. All the answers by Procuring entity reflected here as a `requirementResponses` array according to [ocds_requirements_extension](https://github.com/open-contracting-extensions/ocds_requirements_extension) : 

```
{
  "requestedNeed": {
    "id":"",
    "date": "",
    "procuringEntity":{
      "id": "",
      "name": ""
    },
    "requirementResponses": [
      {
        "id": "",
        "value": "",
        "requirement": {
          "id": ""
        }
      },
      {
        "id": "",
        "value": "",
        "requirement": {
          "id": ""
        }
      }
    ]
  }
}
```

### Calculation

Once Procuring Entities' need is captured, using the values from `requirementResponses` and `conversions` from this `category`, relevant suitable variants of items from same category can be calculated and particular options from related eGP eCatalogue offered. For this need another one high-level array is included - `availableVariants`. 

**Available variants**

Each item element of this array together with a general information contains also:

- forecast of efficiency (described with a [ocds_metrics_extension](https://github.com/open-contracting-extensions/ocds_metrics_extension))
- relevant specific targets to be used to generate a technical specification (described with a  [ocds_metrics_extension](https://github.com/open-contracting-extensions/ocds_metrics_extension))
- average value of price for the SKUs available in eGP eCatalogue (calculated dynamically using price range from relevant profile of eGP eCatalogue)
- array of the specific SKUs available in eGP eCatalogue  (taken from relevant profile of eGP eCatalogue)   

```
{
  "availableVariants": [
    {
      "id": "",
      "relatedItem": "2",
      "quantity": "",
      "forecasts": [
        {
          "id": "001",
          "title": "Payback Period",
          "observations": [
            {
              "id": "",
              "note": "Unit per hours",
              "measure": "",
              "unit": {
                "id": "",
                "name": "hour"
              }
            }
          ]
        },
        {
          "id": "002",
          "title": "Lifetime Savings / Unit",
          "observations": [
            {
              "id": "",
              "note": "Electricity",
              "measure": "",
              "unit": {
                "id": "",
                "name": "kWh"
              }
            },
            {
              "id": "",
              "note": "Financial",
              "measure": "",
              "unit": {
                "id": "",
                "name": "UAH"
              }
            }
          ]
        }
      ],
      "targets": [
        {
          "id": "",
          "description": "",
          "observations": [
            {
              "id": "",
              "notes": ""
            }
          ]
        },
        {
          "id": "",
          "description": "Item classification",
          "observations": [
            {
              "id": "",
              "notes": "",
              "measure": ""
            }
          ]
        }
      ],
      "avgValue": {},
      "relatedProducts": []
    }
  ]
}
```