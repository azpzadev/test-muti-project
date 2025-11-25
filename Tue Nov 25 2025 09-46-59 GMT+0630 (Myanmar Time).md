#B2BSHO235240906
## Ar လာခေါ်သည့် date => 2025-11-15 04:31:39
## Edit လာခေါ်သည့် date => 2025-11-18 02:20:01


#B2BSHO666065706
## AR payload 
`{
  "Tax": 0,
  "DocNum": 50019211,
  "Status": "Success",
  "Details": [
    {
      "BaseRef": "746776",
      "FreeText": null,
      "ItemCode": "3211MN01Z-60",
      "Quantity": 10,
      "U_Remark": "50012487 |||0.00",
      "LineTotal": "265000.000000",
      "UnitPrice": 26500,
      "ProjectCode": "32TB",
      "CostingCode1": "KP",
      "CostingCode2": "Y14SHCDC",
      "WarehouseCode": "YWHDATB",
      "DiscountPercent": "0.000000"
    },
    {
      "BaseRef": "746776",
      "FreeText": null,
      "ItemCode": "32XX-PK-CHARGES",
      "Quantity": 1,
      "U_Remark": null,
      "LineTotal": "0.000000",
      "UnitPrice": 0,
      "ProjectCode": "32TB",
      "CostingCode1": "KP",
      "CostingCode2": "Y14SHCDC",
      "WarehouseCode": "YWHDATB",
      "DiscountPercent": "0.000000"
    }
  ],
  "DocDate": "2025-08-05T00:00:00+06:30",
  "DocEntry": 2636110,
  "DocTotal": 265000,
  "NumAtCard": "B2BSHO666065706/645464",
  "DocDueDate": "2025-08-05T00:00:00+06:30",
  "CustomerCode": "CYDC2100088"
}
`


#b2b order products
`Illuminate\Database\Eloquent\Collection {#7825
    all: [
      GlobalMarketPlace\Models\Order {#7826
        order_id: "B2BSHO666065706",
        id: 274194,
        doc_entry: "746776",
        doc_num: "50018679",
        edited_order_id: "B2BSHO666065706/645464",
        created_at: "2025-07-04 08:36:57",
        orderProducts: Illuminate\Database\Eloquent\Collection {#7641
          all: [
            GlobalMarketPlace\Models\OrderProduct {#6972
              id: 1123687,
              order_id: 274194,
              total_quantity: 20,
              left_quantity: 10,
              sale_type: "buy",
              item_code: "3211MN01Z-60",
            },
            GlobalMarketPlace\Models\OrderProduct {#6961
              id: 1123688,
              order_id: 274194,
              total_quantity: 20,
              left_quantity: 20,
              sale_type: "buy",
              item_code: "3211MN02ZC-60",
            },
            GlobalMarketPlace\Models\OrderProduct {#6963
              id: 1123689,
              order_id: 274194,
              total_quantity: 10,
              left_quantity: 10,
              sale_type: "buy",
              item_code: "3211MN07KAI-36",
            },
            GlobalMarketPlace\Models\OrderProduct {#6957
              id: 1123690,
              order_id: 274194,
              total_quantity: 20,
              left_quantity: 20,
              sale_type: "buy",
              item_code: "3211MN07KAI-60",
            },
          ],
        },
      },
    ],
  }
`