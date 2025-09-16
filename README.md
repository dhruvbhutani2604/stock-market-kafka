# Stock Market Real-Time Data Streaming with Apache Kafka

## 📊 Project Overview

This project demonstrates a real-time data engineering pipeline for streaming stock market data using Apache Kafka. The system simulates live stock market data by randomly sampling from historical stock data and streaming it through Kafka topics for real-time processing and analysis.

## 🏗️ Architecture

```
Stock Data (CSV) → Kafka Producer → Kafka Topic → Kafka Consumer → Local Display
```

The project consists of:
- **Data Source**: Historical stock market data (`indexProcessed.csv`)
- **Kafka Producer**: Streams random stock data samples to Kafka topic
- **Kafka Consumer**: Consumes and displays real-time stock data locally
- **Local Processing**: Data is displayed in real-time without external storage dependencies

## 🛠️ Technology Stack

- **Programming Language**: Python 3.x
- **Message Streaming**: Apache Kafka
- **Data Processing**: Pandas
- **Development Environment**: Jupyter Notebooks
- **Data Format**: JSON over Kafka topics

## 📁 Project Structure

```
stock-market-kafka-data-engineering-project-main/
├── README.md                    # Project documentation
├── KafkaProducer.ipynb         # Kafka producer notebook
├── KafkaConsumer.ipynb         # Kafka consumer notebook
├── indexProcessed.csv          # Historical stock market dataset
└── command_kafka.txt           # Kafka setup commands reference
```

## 📊 Dataset

The project uses historical stock market data from the `indexProcessed.csv` file, which contains:
- **Index**: Stock index identifier (e.g., HSI)
- **Date**: Trading date
- **Open, High, Low, Close**: Price data
- **Adj Close**: Adjusted closing price
- **Volume**: Trading volume
- **CloseUSD**: Closing price in USD

## 🚀 Setup Instructions

### Prerequisites

1. **Java 8+** (required for Kafka)
2. **Python 3.x**
3. **Apache Kafka** (download from [Apache Kafka](https://kafka.apache.org/downloads))

### Installation

1. **Install Python Dependencies**:
   ```bash
   pip install kafka-python pandas
   ```

2. **Download and Setup Kafka**:
   ```bash
   wget https://downloads.apache.org/kafka/3.3.1/kafka_2.12-3.3.1.tgz
   tar -xvf kafka_2.12-3.3.1.tgz
   cd kafka_2.12-3.3.1
   ```

3. **Start Zookeeper** (Terminal 1):
   ```bash
   bin/zookeeper-server-start.sh config/zookeeper.properties
   ```

4. **Start Kafka Server** (Terminal 2):
   ```bash
   export KAFKA_HEAP_OPTS="-Xmx256M -Xms128M"
   bin/kafka-server-start.sh config/server.properties
   ```

5. **Create Kafka Topic** (Terminal 3):
   ```bash
   bin/kafka-topics.sh --create --topic demo_test --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1
   ```

## 💻 Usage

### Running the Producer

1. Open `KafkaProducer.ipynb` in Jupyter
2. Update the bootstrap server IP if needed (default: `localhost:9092`)
3. Run all cells to start streaming stock data

The producer will:
- Load historical stock data from CSV
- Continuously send random stock records to the `demo_test` topic
- Send one record per second

### Running the Consumer

1. Open `KafkaConsumer.ipynb` in Jupyter
2. Update the bootstrap server IP if needed (default: `localhost:9092`)
3. Run all cells to start consuming and displaying data

The consumer will:
- Connect to the `demo_test` topic
- Display each received message in real-time
- Show formatted JSON data with message counters

## 📈 Features

- **Real-time Data Streaming**: Continuous flow of stock market data
- **Random Data Sampling**: Simulates live market conditions
- **Local Processing**: No external dependencies or cloud services required
- **JSON Format**: Structured data exchange between producer and consumer
- **Real-time Display**: Immediate visualization of streaming data

## 🔧 Configuration

### Kafka Producer Settings
- **Topic**: `demo_test`
- **Bootstrap Server**: `localhost:9092` (modify as needed)
- **Data Rate**: 1 record per second
- **Data Format**: JSON

### Kafka Consumer Settings
- **Topic**: `demo_test`
- **Bootstrap Server**: `localhost:9092` (modify as needed)
- **Display Format**: Pretty-printed JSON with separators

## 🎯 Use Cases

This project demonstrates:
- Real-time data streaming concepts
- Kafka producer-consumer patterns
- Data engineering pipeline basics
- Real-time data visualization
- Message queue systems

## 📝 Notes

- The system uses local Kafka setup for simplicity
- Data is displayed in real-time without persistent storage
- Modify bootstrap server addresses for distributed setups
- The producer runs indefinitely until manually stopped
- Consumer displays all messages received from the topic

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements or additional features.

## 📄 License

This project is open source and available under the MIT License.