Welcome to the libsnark-tutorial wiki!
###  src/Model.cpp-
Just a program to check the condition that `(Block-Chain/Ledger) - (newly mined block) = (Remaining Balance)`. Works over just one pb_variable for each of the three entities.

### src/model2.cpp - 
Similar to model.cpp but it now operates over a whole array  of elements i.e `(Block-Chain/Ledger)[i] - (newly mined block)[i] = (Remaining Balance)[i]`. Also it have addtional hash check constraint. Contain additional function for example coverting `integer to 512 bit bit-vector`.

### src/model3.cpp-
Same model as model2.cpp bur the proving system is changed to `Groth 16`. There are a few details that I still have to figure out.
1. `typedef libff::default_ec_pp ppT` - This is required since the `Groth 16` proof system works over elliptic pairings.
2. `typedef libff::Fr<ppT> FieldT` - Declaring pb_varibles under this field. Am I doing this correctly?. But anyhow, It works and there is a reduction in proving time and verification time.

### src/Verfier.cpp - 
 