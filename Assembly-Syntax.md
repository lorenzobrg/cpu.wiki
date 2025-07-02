<div align="center">
  <table>
    <thead>
      <tr>
        <th>Assembly Syntax</th>
        <th>Meaning</th>
        <th>Opcode</th>
        <th>Rs</th>
        <th>Rt</th>
        <th>Rd</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>add Rs, Rt, Rd</td>
        <td>R[d] ← R[s] + R[t]</td>
        <td>0009</td>
        <td>s</td>
        <td>t</td>
        <td>d</td>
      </tr>
      <tr>
        <td>sub Rs, Rt, Rd</td>
        <td>R[d] ← R[s] - R[t]</td>
        <td>0001</td>
        <td>s</td>
        <td>t</td>
        <td>d</td>
      </tr>
      <tr>
        <td>and Rs, Rt, Rd</td>
        <td>R[d] ← R[s] & R[t]</td>
        <td>0010</td>
        <td>s</td>
        <td>t</td>
        <td>d</td>
      </tr>
      <tr>
        <td>or Rs, Rt, Rd</td>
        <td>R[d] ← R[s] | R[t]</td>
        <td>0011</td>
        <td>s</td>
        <td>t</td>
        <td>d</td>
      </tr>
      <tr>
        <td>lw</td>
        <td>R[2] ← M[Addr]</td>
        <td>0100</td>
        <td colspan="3" align="center">12-bit Address</td>
      </tr>
      <tr>
        <td>sw</td>
        <td>M[Addr] ← R[2]</td>
        <td>0101</td>
        <td colspan="3" align="center">12-bit Address</td>
      </tr>
      <tr>
        <td>beq</td>
        <td>if zero_flag → PC ← Addr &lt;&lt; 1</td>
        <td>0110</td>
        <td colspan="3" align="center">12-bit Address</td>
      </tr>
      <tr>
        <td>jmp</td>
        <td>PC ← Addr &lt;&lt; 1</td>
        <td>0111</td>
        <td colspan="3" align="center">12-bit Address</td>
      </tr>
    </tbody>
  </table>
  <p align="center">Table 5. Assembler Instruction Set</p>
</div>
