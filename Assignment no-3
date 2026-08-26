<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Nested Tables Assignment</title>
</head>
<body>

    <h2>Nested Tables</h2>

    <!-- Main Outer Table -->
    <table border="1" cellpadding="5" cellspacing="0">
        
        <!-- Row 1: Headers -->
        <tr>
            <th>Header column 1</th>
            <th>Header column 2</th>
            <th>Header column 3</th>
            <th>Header column 4</th>
        </tr>

        <!-- Row 2 -->
        <tr>
            <td>Row 2 - Item 1</td>
            <td>Row 2 - Item 2</td>
            
            <!-- Rowspan=2 for Nested Table 1 -->
            <td rowspan="2">
                Row 2: Nested Table 1<br><br>
                <!-- Inner Table 1 -->
                <table border="1" cellpadding="3" cellspacing="0">
                    <tr>
                        <th>Row 1 Header</th>
                        <td>item</td>
                    </tr>
                    <tr>
                        <th>Row 2 Header</th>
                        <td>item</td>
                    </tr>
                    <tr>
                        <th>Row 2 Header</th>
                        <td>item</td>
                    </tr>
                </table>
            </td>

            <td>Row 2 - Item 4<br>A second line</td>
        </tr>

        <!-- Row 3 -->
        <tr>
            <!-- Nested Table 2 inside Row 3, Cell 1 -->
            <td>
                Row 3: Nested Table 2<br><br>
                <!-- Inner Table 2 -->
                <table border="1" cellpadding="3" cellspacing="0">
                    <tr>
                        <th>Row 1 Header</th>
                        <td>item</td>
                    </tr>
                    <tr>
                        <th>Row 2 Header</th>
                        <td>item</td>
                    </tr>
                </table>
            </td>

            <td>Row 3 - Item 2</td>
            <!-- Column 3 skipped because of rowspan from Row 2 -->
            <td>Row 3 - Item 3</td>
        </tr>

        <!-- Row 4 -->
        <tr>
            <td>Row 4 - Item 1</td>
            <td>Row 4 - Item 2</td>
            <td colspan="2">Row 4 - Item 3</td>
        </tr>

        <!-- Row 5 -->
        <tr>
            <td colspan="4">Row 5 - Last row of outer table</td>
        </tr>

    </table>

</body>
</html>
