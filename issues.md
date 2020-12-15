- SV struct-s don't play nicely with VHDL record-s (10.4 version) but resolved in **Version 2020.1 Revision 2020.02**
- Does not allow interfaces to generate modport inside the generate blocks.
    ```
    parameter  TOTAL_SLAVES  = 2;
    localparam TOTAL_MASTERS = 1;
    
    generate
        for (genvar i=0; i<TOTAL_MASTERS; i++) begin : Master //genvar i; for (i=0; i<TOTAL_MASTERS; i++) begin : Master
            modport M ( 
                input  .CLK(CLK),
                input  .RESET_N(RESET_N),
    
                output .SEL(MASTER_SEL[i])
            );
        end
    endgenerate
    
    generate
        for (genvar j=0;j<TOTAL_SLAVES;j++) begin : Slave //genvar j; for (j=0;j<TOTAL_SLAVES;j++) begin : Slave
            modport S (
    
                input  .CLK(CLK),
                input  .RESET_N(RESET_N),
    
                input  .SEL(SLAVE_SEL[j])
            );
        end
    endgenerate
    ```
    - Solution is to generate a single modport but with :
    ```    
    virtual class BitwiseBusOps #(parameter int VEC_WIDTH=8);
        static function logic [VEC_WIDTH-1:0] OR (logic [VEC_WIDTH-1:0] array_of_vectors[]);
            automatic logic [11:0] temp_result = '0;
            foreach (array_of_vectors[m]) begin //for (int m=0; m< array_of_vectors.size(); m++) begin
                temp_result = temp_result | array_of_vectors[m]; //DEBUG: $display("temp_result[%0d]=%0h", m, temp_result);
            end
            OR = temp_result; //return temp_result;
        endfunction
    endclass 
    
    parameter  TOTAL_SLAVES  = 2;
    localparam TOTAL_MASTERS = 1;
    
    // CPU IF:
    logic [CPU_INTERFACE_DATA_WIDTH-1:0]    MASTER_DIN  [TOTAL_MASTERS] = '{default:0} ;
    logic [CPU_INTERFACE_DATA_WIDTH-1:0]    MASTER_DOUT [TOTAL_MASTERS] = '{default:0} ;    
    logic [CPU_INTERFACE_DATA_WIDTH-1:0]    SLAVE_DIN  [TOTAL_SLAVES]   = '{default:0} ;
    logic [CPU_INTERFACE_DATA_WIDTH-1:0]    SLAVE_DOUT [TOTAL_SLAVES]   = '{default:0} ;
    
    modport Master ( 
        input  CLK,
        input  RESET_N,
    
        output MASTER_DIN,
        input  MASTER_DOUT
    );
    
    modport Slave (
        input  CLK,
        input  RESET_N,
    
        input  SLAVE_DIN,
        output SLAVE_DOUT
    );

    always_comb begin
        // Master-outputs to Slave-inputs:
        foreach (SLAVE_DIN[k]) begin //for (int k=0; k<TOTAL_SLAVES; k++) begin
            SLAVE_DIN[k]  = BitwiseBusOps#(32)::OR( MASTER_DIN ); 
        end
        
        // Slave-outputs to Master-inputs:
        foreach (MASTER_DOUT[m]) begin
            MASTER_DOUT[m]    = BitwiseBusOps#(32)::OR( SLAVE_DOUT ); 
        end
    end
    ```