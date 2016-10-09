A snippet of the current JSON output:

```
{
   "Test number 2." : {
      "error_message" : null,
      "file_text" : "Input line 11\nInput line 12\nInput line 13\n",
      "input_text" : null,
      "input_file_name" : "/tmp/tmp3opqeytj.pvcheck.tmp",
      "summary" : {
         "SECT A" : 2,
         "SECT C" : 2,
         "SECT D" : 1,
         "SECT B" : 2,
         "<program>" : 2
      },
      "check_res_out" : {
         "summary" : {
            "SECT C" : 2,
            "SECT A" : 2,
            "<program>" : 2,
            "SECT B" : 2,
            "SECT D" : 1
         },
         "check_data" : {
            "SECT D" : {
               "extra" : [],
               "section status" : "missing"
            },
            "SECT B" : {
               "secresult" : {
                  "result" : [
                     "0",
                     "0",
                     "0",
                     "0",
                     "0"
                  ],
                  "target" : [
                     "0\n",
                     "0\n",
                     "1\n",
                     "1\n",
                     "0\n"
                  ],
                  "tot lines" : 5,
                  "wdiff" : {
                     "output" : "b'/tmp/tmp2sdbsoo2.res.pvcheck.tmp: 5 words  3 60% common  0 0% deleted  2 40% changed\\n/tmp/tmpfx7ulv2k.target.pvcheck.tmp: 5 words  3 60% common  0 0% inserted  2 40% changed\\n'",
                     "code" : 1
                  },
                  "code" : 2,
                  "wrong lines" : [
                     [
                        2,
                        "0",
                        "1"
                     ],
                     [
                        3,
                        "0",
                        "1"
                     ]
                  ]
               },
               "section status" : "ok"
            },
            "SECT A" : {
               "section status" : "ok",
               "secresult" : {
                  "target" : [
                     "A 1\n",
                     "B 0\n"
                  ],
                  "result" : [
                     "A 0",
                     "B 0"
                  ],
                  "wrong lines" : [
                     [
                        0,
                        "A 0",
                        "A 1"
                     ]
                  ],
                  "code" : 2,
                  "wdiff" : {
                     "output" : "b'/tmp/tmp60f1f9_f.res.pvcheck.tmp: 4 words  3 75% common  0 0% deleted  1 25% changed\\n/tmp/tmphuyph23t.target.pvcheck.tmp: 4 words  3 75% common  0 0% inserted  1 25% changed\\n'",
                     "code" : 1
                  },
                  "tot lines" : 2
               }
            },
            "SECT C" : {
               "section status" : "ok",
               "secresult" : {
                  "wrong lines" : [
                     [
                        0,
                        "This line is 100% correct.",
                        "This line is 10% correct."
                     ]
                  ],
                  "code" : 2,
                  "wdiff" : {
                     "output" : "b'/tmp/tmpldjl3elf.res.pvcheck.tmp: 5 words  4 80% common  0 0% deleted  1 20% changed\\n/tmp/tmps8lfxth9.target.pvcheck.tmp: 5 words  4 80% common  0 0% inserted  1 20% changed\\n'",
                     "code" : 1
                  },
                  "tot lines" : 1,
                  "target" : [
                     "This line is 10% correct.\n"
                  ],
                  "result" : [
                     "This line is 100% correct."
                  ]
               }
            }
         }
      },
      "order" : 2,
      "output" : [
         "[SECT A]",
         "A 0",
         "B 0",
         "",
         "[SECT B]",
         "0",
         "0",
         "0",
         "0",
         "0",
         "",
         "[SECT C]",
         "This line is 100% correct.",
         "",
         ""
      ]
   },
   "Test number 1." : {
      "input_file_name" : "/tmp/tmp6i_rh0yy.pvcheck.tmp",
      "input_text" : null,
      "error_message" : null,
      "file_text" : "Input line 1\nInput line 2\nInput line 3\n",
      "output" : [
         "[SECT A]",
         "A 0",
         "B 0",
         "",
         "[SECT B]",
         "0",
         "0",
         "0",
         "0",
         "0",
         "",
         "[SECT C]",
         "This line is 100% correct.",
         "",
         ""
      ],
      "summary" : {
         "SECT C" : 0,
         "SECT A" : 0,
         "<program>" : 1,
         "SECT D" : 1,
         "SECT B" : 0
      },
      "order" : 1,
      "check_res_out" : {
         "summary" : {
            "<program>" : 1,
            "SECT D" : 1,
            "SECT B" : 0,
            "SECT C" : 0,
            "SECT A" : 0
         },
         "check_data" : {
            "SECT D" : {
               "section status" : "missing",
               "extra" : []
            },
            "SECT B" : {
               "section status" : "ok",
               "secresult" : {
                  "target" : [
                     "0\n",
                     "0\n",
                     "0\n",
                     "0\n",
                     "0\n"
                  ],
                  "result" : [
                     "0",
                     "0",
                     "0",
                     "0",
                     "0"
                  ],
                  "wrong lines" : [],
                  "code" : 0,
                  "wdiff" : {
                     "code" : 0,
                     "output" : "b'/tmp/tmpnevr92jn.res.pvcheck.tmp: 5 words  5 100% common  0 0% deleted  0 0% changed\\n/tmp/tmpjnqqnmwt.target.pvcheck.tmp: 5 words  5 100% common  0 0% inserted  0 0% changed\\n'"
                  },
                  "tot lines" : 5
               }
            },
            "SECT C" : {
               "section status" : "ok",
               "secresult" : {
                  "code" : 0,
                  "wrong lines" : [],
                  "tot lines" : 1,
                  "wdiff" : {
                     "output" : "b'/tmp/tmpz4yx80vr.res.pvcheck.tmp: 5 words  5 100% common  0 0% deleted  0 0% changed\\n/tmp/tmpn1khbycr.target.pvcheck.tmp: 5 words  5 100% common  0 0% inserted  0 0% changed\\n'",
                     "code" : 0
                  },
                  "result" : [
                     "This line is 100% correct."
                  ],
                  "target" : [
                     "This line is 100% correct.\n"
                  ]
               }
            },
            "SECT A" : {
               "secresult" : {
                  "code" : 0,
                  "wrong lines" : [],
                  "tot lines" : 2,
                  "wdiff" : {
                     "code" : 0,
                     "output" : "b'/tmp/tmp34959aha.res.pvcheck.tmp: 4 words  4 100% common  0 0% deleted  0 0% changed\\n/tmp/tmpswjtz9pw.target.pvcheck.tmp: 4 words  4 100% common  0 0% inserted  0 0% changed\\n'"
                  },
                  "result" : [
                     "A 0",
                     "B 0"
                  ],
                  "target" : [
                     "A 0\n",
                     "B 0\n"
                  ]
               },
               "section status" : "ok"
            }
         }
      }
   },
   "Example of use of external file" : {
      "error_message" : null,
      "file_text" : null,
      "input_text" : null,
      "input_file_name" : "external.dat",
      "summary" : {
         "SECT A" : 0,
         "<program>" : 2,
         "SECT B" : 2
      },
      "order" : 0,
      "check_res_out" : {
         "check_data" : {
            "SECT A" : {
               "secresult" : {
                  "wdiff" : {
                     "output" : "b'/tmp/tmp4gx5uw1t.res.pvcheck.tmp: 4 words  4 100% common  0 0% deleted  0 0% changed\\n/tmp/tmpmj_v6k2y.target.pvcheck.tmp: 4 words  4 100% common  0 0% inserted  0 0% changed\\n'",
                     "code" : 0
                  },
                  "tot lines" : 2,
                  "wrong lines" : [],
                  "code" : 0,
                  "target" : [
                     "A 0\n",
                     "B 0\n"
                  ],
                  "result" : [
                     "A 0",
                     "B 0"
                  ]
               },
               "section status" : "ok"
            },
            "SECT B" : {
               "extra" : [
                  "SECT C"
               ],
               "secresult" : {
                  "code" : 2,
                  "wrong lines" : [],
                  "tot lines" : 3,
                  "wdiff" : {
                     "output" : "b'/tmp/tmp8ymifz5_.res.pvcheck.tmp: 5 words  3 60% common  2 40% deleted  0 0% changed\\n/tmp/tmpveeyvc6v.target.pvcheck.tmp: 3 words  3 100% common  0 0% inserted  0 0% changed\\n'",
                     "code" : 1
                  },
                  "result" : [
                     "0",
                     "0",
                     "0",
                     "0",
                     "0"
                  ],
                  "target" : [
                     "0\n",
                     "0\n",
                     "0\n"
                  ]
               },
               "section status" : "ok"
            }
         },
         "summary" : {
            "SECT A" : 0,
            "<program>" : 2,
            "SECT B" : 2
         }
      },
      "output" : [
         "[SECT A]",
         "A 0",
         "B 0",
         "",
         "[SECT B]",
         "0",
         "0",
         "0",
         "0",
         "0",
         "",
         "[SECT C]",
         "This line is 100% correct.",
         "",
         ""
      ]
   }
}
```

Some comments:

* the `input_text` field is never used;
* the `wdiff` format is the plain output from the wdiff command; a better name would be `similarity`, containing a number (percentage)
* the `summary` section should not be contained in the JSON, but computed on the basis of some values contained in the JSON itself
* the nesting of the dictionary must be flattened
