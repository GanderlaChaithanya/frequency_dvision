# frequency_dvision by 1.5
module clk_div_1p5 (
    input  clk,
    input  reset,
    output clk_out
);

reg [1:0] count=2'b00, next_count;
reg en_pos, en_neg;

// Next state
always @(*) begin
    if (count == 2'd2)
        next_count = 2'd0;
    else
        next_count = count + 1;
end

// Counter + posedge enable
always @(posedge clk or posedge reset) begin
    if (reset) begin
        count  <= 2'd0;
        en_pos <= 1'b0;
    end
    else begin
        count  <= next_count;
        en_pos <= (next_count == 2'd0);   // one-cycle pulse
    end
end

// Negedge enable
always @(negedge clk or posedge reset) begin
    if (reset)
        en_neg <= 1'b0;
    else
        en_neg <= (count == 2'd1);        // mid-cycle pulse
end

assign clk_out = en_pos ^ en_neg;

endmodule
