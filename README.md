# making-a-grpahs-in-the-html-and-the-website-and-the-repositery-and-the-grapghs-a
amazon monthly tracker and the busniess grapghs and the busniess tracker 


/// here this is the html code and through this code you will  make the bsuniess and the other types of the bussniesses like that and here is the full project 
overview of  that    and   make the money through this   process and make the  money through this ,,,  making the  grapghs and other type of the things like that 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Budget Visualization Dashboard</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
            padding: 20px;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: linear-gradient(135deg, #4b6cb7 0%, #182848 100%);
            color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1fr;
            grid-gap: 25px;
            margin-bottom: 30px;
        }
        
        @media (max-width: 1100px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
        }
        
        .card {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .card-title {
            font-size: 1.5rem;
            color: #182848;
        }
        
        .data-form {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            margin-bottom: 30px;
        }
        
        .form-title {
            font-size: 1.5rem;
            color: #182848;
            margin-bottom: 20px;
        }
        
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 25px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #444;
        }
        
        input, select {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            transition: border 0.3s;
        }
        
        input:focus, select:focus {
            outline: none;
            border-color: #4b6cb7;
        }
        
        .btn {
            background-color: #4b6cb7;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 5px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .btn:hover {
            background-color: #3a5795;
        }
        
        .btn-generate {
            display: block;
            margin: 20px auto 0;
            padding: 14px 40px;
            font-size: 1.1rem;
        }
        
        .chart-container {
            position: relative;
            height: 300px;
            width: 100%;
        }
        
        .instructions {
            background-color: #f0f7ff;
            border-left: 4px solid #4b6cb7;
            padding: 20px;
            margin-top: 20px;
            border-radius: 5px;
        }
        
        .instructions h3 {
            margin-bottom: 10px;
            color: #182848;
        }
        
        .instructions ul {
            padding-left: 20px;
        }
        
        .instructions li {
            margin-bottom: 8px;
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #ddd;
            color: #666;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .dashboard {
                grid-gap: 20px;
            }
            
            .card, .data-form {
                padding: 20px;
            }
            
            .form-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Student Budget Visualization Dashboard</h1>
            <p class="subtitle">Enter your financial data and visualize it through different types of charts</p>
        </header>
        
        <main>
            <section class="data-form">
                <h2 class="form-title">Enter Your Financial Data</h2>
                
                <div class="form-grid">
                    <div class="form-group">
                        <label for="month">Current Month</label>
                        <select id="month">
                            <option value="January">January</option>
                            <option value="February">February</option>
                            <option value="March">March</option>
                            <option value="April">April</option>
                            <option value="May">May</option>
                            <option value="June">June</option>
                            <option value="July">July</option>
                            <option value="August">August</option>
                            <option value="September">September</option>
                            <option value="October">October</option>
                            <option value="November">November</option>
                            <option value="December">December</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="total-income">Total Monthly Income ($)</label>
                        <input type="number" id="total-income" min="0" step="100" value="1500">
                    </div>
                    
                    <div class="form-group">
                        <label for="total-expenses">Total Monthly Expenses ($)</label>
                        <input type="number" id="total-expenses" min="0" step="100" value="1200">
                    </div>
                </div>
                
                <h3 style="margin-bottom: 15px; color: #182848;">Expense Categories</h3>
                
                <div class="form-grid">
                    <div class="form-group">
                        <label for="rent">Rent/Housing ($)</label>
                        <input type="number" id="rent" min="0" step="10" value="500">
                    </div>
                    
                    <div class="form-group">
                        <label for="food">Food/Groceries ($)</label>
                        <input type="number" id="food" min="0" step="10" value="250">
                    </div>
                    
                    <div class="form-group">
                        <label for="transportation">Transportation ($)</label>
                        <input type="number" id="transportation" min="0" step="10" value="150">
                    </div>
                    
                    <div class="form-group">
                        <label for="entertainment">Entertainment ($)</label>
                        <input type="number" id="entertainment" min="0" step="10" value="100">
                    </div>
                    
                    <div class="form-group">
                        <label for="utilities">Utilities ($)</label>
                        <input type="number" id="utilities" min="0" step="10" value="100">
                    </div>
                    
                    <div class="form-group">
                        <label for="other">Other Expenses ($)</label>
                        <input type="number" id="other" min="0" step="10" value="100">
                    </div>
                </div>
                
                <button class="btn btn-generate" id="generate-btn">Generate Visualizations</button>
                
                <div class="instructions">
                    <h3>How to Use This Dashboard</h3>
                    <ul>
                        <li>Enter your monthly income and expense data in the fields above</li>
                        <li>Click "Generate Visualizations" to update all charts with your data</li>
                        <li>Four different types of charts will display your financial information</li>
                        <li>Hover over chart elements to see detailed values</li>
                    </ul>
                </div>
            </section>
            
            <section class="dashboard">
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Monthly Budget Allocation</h2>
                    </div>
                    <div class="chart-container">
                        <canvas id="budget-chart"></canvas>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Expense Distribution (Pie Chart)</h2>
                    </div>
                    <div class="chart-container">
                        <canvas id="pie-chart"></canvas>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Income vs Expenses (Histogram)</h2>
                    </div>
                    <div class="chart-container">
                        <canvas id="histogram-chart"></canvas>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">My Money Flow</h2>
                    </div>
                    <div class="chart-container">
                        <canvas id="money-chart"></canvas>
                    </div>
                </div>
            </section>
        </main>
        
        <footer>
            <p>Student Budget Visualization Dashboard &copy; 2023 | Designed for Financial Awareness</p>
        </footer>
    </div>

    <script>
        // Get DOM elements
        const generateBtn = document.getElementById('generate-btn');
        const monthSelect = document.getElementById('month');
        const totalIncomeInput = document.getElementById('total-income');
        const totalExpensesInput = document.getElementById('total-expenses');
        const rentInput = document.getElementById('rent');
        const foodInput = document.getElementById('food');
        const transportationInput = document.getElementById('transportation');
        const entertainmentInput = document.getElementById('entertainment');
        const utilitiesInput = document.getElementById('utilities');
        const otherInput = document.getElementById('other');
        
        // Chart instances
        let budgetChart, pieChart, histogramChart, moneyChart;
        
        // Initialize charts when page loads
        document.addEventListener('DOMContentLoaded', function() {
            generateCharts();
        });
        
        // Generate charts when button is clicked
        generateBtn.addEventListener('click', generateCharts);
        
        // Function to generate all charts
        function generateCharts() {
            // Get input values
            const month = monthSelect.value;
            const totalIncome = parseFloat(totalIncomeInput.value);
            const totalExpenses = parseFloat(totalExpensesInput.value);
            const rent = parseFloat(rentInput.value);
            const food = parseFloat(foodInput.value);
            const transportation = parseFloat(transportationInput.value);
            const entertainment = parseFloat(entertainmentInput.value);
            const utilities = parseFloat(utilitiesInput.value);
            const other = parseFloat(otherInput.value);
            
            // Calculate savings
            const savings = totalIncome - totalExpenses;
            
            // Expense categories data
            const expenseCategories = ['Rent', 'Food', 'Transportation', 'Entertainment', 'Utilities', 'Other'];
            const expenseData = [rent, food, transportation, entertainment, utilities, other];
            
            // Colors for charts
            const colors = [
                '#4b6cb7', '#20c997', '#fd7e14', '#e83e8c', '#ffc107', '#6f42c1',
                '#17a2b8', '#28a745', '#dc3545', '#343a40'
            ];
            
            // Destroy existing charts if they exist
            if (budgetChart) budgetChart.destroy();
            if (pieChart) pieChart.destroy();
            if (histogramChart) histogramChart.destroy();
            if (moneyChart) moneyChart.destroy();
            
            // 1. Monthly Budget Allocation Chart (Bar Chart)
            const budgetCtx = document.getElementById('budget-chart').getContext('2d');
            budgetChart = new Chart(budgetCtx, {
                type: 'bar',
                data: {
                    labels: ['Income', 'Expenses', 'Savings'],
                    datasets: [{
                        label: `Amount ($) for ${month}`,
                        data: [totalIncome, totalExpenses, savings],
                        backgroundColor: [
                            'rgba(75, 108, 183, 0.7)',
                            'rgba(253, 126, 20, 0.7)',
                            'rgba(32, 201, 151, 0.7)'
                        ],
                        borderColor: [
                            'rgb(75, 108, 183)',
                            'rgb(253, 126, 20)',
                            'rgb(32, 201, 151)'
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            position: 'top'
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return `${context.dataset.label}: $${context.raw}`;
                                }
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: 'Amount ($)'
                            }
                        }
                    }
                }
            });
            
            // 2. Expense Distribution Pie Chart
            const pieCtx = document.getElementById('pie-chart').getContext('2d');
            pieChart = new Chart(pieCtx, {
                type: 'pie',
                data: {
                    labels: expenseCategories,
                    datasets: [{
                        label: 'Expenses',
                        data: expenseData,
                        backgroundColor: colors,
                        borderColor: colors.map(color => color.replace('0.7', '1')),
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'right',
                            labels: {
                                padding: 20
                            }
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    const label = context.label || '';
                                    const value = context.raw || 0;
                                    const total = context.dataset.data.reduce((a, b) => a + b, 0);
                                    const percentage = Math.round((value / total) * 100);
                                    return `${label}: $${value} (${percentage}%)`;
                                }
                            }
                        }
                    }
                }
            });
            
            // 3. Income vs Expenses Histogram
            const histogramCtx = document.getElementById('histogram-chart').getContext('2d');
            histogramChart = new Chart(histogramCtx, {
                type: 'bar',
                data: {
                    labels: expenseCategories,
                    datasets: [
                        {
                            label: 'Expenses ($)',
                            data: expenseData,
                            backgroundColor: 'rgba(253, 126, 20, 0.7)',
                            borderColor: 'rgb(253, 126, 20)',
                            borderWidth: 1
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            position: 'top'
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: 'Amount ($)'
                            }
                        },
                        x: {
                            title: {
                                display: true,
                                text: 'Expense Categories'
                            }
                        }
                    }
                }
            });
            
            // 4. My Money Flow Chart (Line Chart)
            // Generate some sample historical data for the selected month
            const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
            const currentMonthIndex = months.indexOf(month.substring(0, 3));
            
            // Generate data for the last 6 months including current
            const lastMonths = [];
            const incomeData = [];
            const expenseDataHistory = [];
            
            for (let i = 5; i >= 0; i--) {
                const monthIndex = (currentMonthIndex - i + 12) % 12;
                lastMonths.push(months[monthIndex]);
                
                // Generate some variation in historical data
                const incomeVariation = totalIncome * (0.8 + Math.random() * 0.4);
                const expenseVariation = totalExpenses * (0.7 + Math.random() * 0.6);
                
                incomeData.push(Math.round(incomeVariation));
                expenseDataHistory.push(Math.round(expenseVariation));
            }
            
            const moneyCtx = document.getElementById('money-chart').getContext('2d');
            moneyChart = new Chart(moneyCtx, {
                type: 'line',
                data: {
                    labels: lastMonths,
                    datasets: [
                        {
                            label: 'Income',
                            data: incomeData,
                            borderColor: 'rgb(75, 108, 183)',
                            backgroundColor: 'rgba(75, 108, 183, 0.1)',
                            borderWidth: 3,
                            fill: true,
                            tension: 0.4
                        },
                        {
                            label: 'Expenses',
                            data: expenseDataHistory,
                            borderColor: 'rgb(253, 126, 20)',
                            backgroundColor: 'rgba(253, 126, 20, 0.1)',
                            borderWidth: 3,
                            fill: true,
                            tension: 0.4
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            position: 'top'
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: 'Amount ($)'
                            }
                        },
                        x: {
                            title: {
                                display: true,
                                text: 'Month'
                            }
                        }
                    }
                }
            });
        }
    </script>
</body>
</html>
