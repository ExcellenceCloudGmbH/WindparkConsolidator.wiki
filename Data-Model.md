{
  "models": [
    {
      "class": {
        "name": "Account",
        "settings": {
          "is_upload_model": false,
          "is_calculatable": false,
          "file_path": null,
          "defining_fields": ["account_id", "account_name"]
        },
        "columns": [
          {
            "column_name": "account_id",
            "data_type": "TextField",
            "default_value": null,
            "to": null,
            "on_delete": null
          },
          {
            "column_name": "account_name",
            "data_type": "TextField",
            "default_value": null,
            "to": null,
            "on_delete": null
          }
        ],
        "comments": {
          "upload_comment": null,
          "calculation_comment": null
        }
      }
    },
    {
      "class": {
        "name": "Transaction",
        "settings": {
          "is_upload_model": true,
          "is_calculatable": true,
          "file_path": "/uploads/transactions/",
          "defining_fields": ["transaction_id", "account", "amount", "date"]
        },
        "columns": [
          {
            "column_name": "transaction_id",
            "data_type": "TextField",
            "default_value": null,
            "to": null,
            "on_delete": null
          },
          {
            "column_name": "account",
            "data_type": "ForeignKey",
            "default_value": null,
            "to": "Account",
            "on_delete": "CASCADE"
          },
          {
            "column_name": "amount",
            "data_type": "FloatField",
            "default_value": null,
            "to": null,
            "on_delete": null
          },
          {
            "column_name": "date",
            "data_type": "DateTimeField",
            "default_value": null,
            "to": null,
            "on_delete": null
          }
        ],
        "comments": {
          "upload_comment": null,
          "calculation_comment": null
        }
      }
    },
    {
      "class": {
        "name": "Quarter",
        "settings": {
          "is_upload_model": true,
          "is_calculatable": true,
          "file_path": "/uploads/quarters/",
          "defining_fields": ["quarter_id", "date"]
        },
        "columns": [
          {
            "column_name": "quarter_id",
            "data_type": "TextField",
            "default_value": null,
            "to": null,
            "on_delete": null
          },
          {
            "column_name": "date",
            "data_type": "DateTimeField",
            "default_value": null,
            "to": null,
            "on_delete": null
          }
        ],
        "comments": {
          "upload_comment": "Every quarter, the financial data from the wind parks is uploaded and consolidated. This includes actual and forecasted cashflows.",
          "calculation_comment": null
        }
      }
    },
    {
      "class": {
        "name": "Report",
        "settings": {
          "is_upload_model": false,
          "is_calculatable": true,
          "file_path": "/downloads/reports/",
          "defining_fields": ["report_id", "quarter", "file"]
        },
        "columns": [
          {
            "column_name": "report_id",
            "data_type": "TextField",
            "default_value": null,
            "to": null,
            "on_delete": null
          },
          {
            "column_name": "quarter",
            "data_type": "ForeignKey",
            "default_value": null,
            "to": "Quarter",
            "on_delete": "CASCADE"
          },
          {
            "column_name": "file",
            "data_type": "FileField",
            "default_value": null,
            "to": null,
            "on_delete": null
          }
        ],
        "comments": {
          "upload_comment": null,
          "calculation_comment": "After the data is consolidated, a report is generated. This report is an Excel file that contains the consolidated transactions. The file is then saved in the 'file' field of the Report model."
        }
      }
    }
  ]
}